# Libraries Used
A* was used to provide highly intelligent pathfinding AIs.

# Enemy AI

    public class EnemyAI : NetworkBehaviour
    {
    public string id;

    [ContextMenu("Generate guid for id")]
    private void GenerateGuid()
    {
        id = System.Guid.NewGuid().ToString();
    }

    public Transform target;
    public float targetTolerance;

    public float waypointTolerance;

    public EnemyStates currentState = EnemyStates.Patroling;

    public UnityEvent OnReachedTarget;

    public float speed = 200f;
    public float nextWaypointDistance = 3f;

    public Path path;
    public int currentWaypoint = 0;
    public bool reachedEndOfPath = false;

    public bool runIfPlayerIsClose;
    public float runDistance;
    public float DistanceFromPlayer;
    public LayerMask runLayer;
    public Transform tempTarget;
    public Transform tempTargetPrefab;

    public Seeker seeker;
    public Rigidbody2D rb;

    public Animator animator;

    public bool canMove = true;

    public float timeBetweenAttacks;
    bool canAttack = true;
    public float timeSinceLastAttack = 0;

    public bool waitingForReEnable;

    public GameObject projectile;
    public Transform Firepoint;

    public LayerMask targetLayer;

    public bool stunned;

Sets up the path generator

  // Start is called before the first frame update
    void Start()
    {
        seeker = GetComponent<Seeker>();
        rb = GetComponent<Rigidbody2D>();

        animator = GetComponent<Animator>();

        if(!isServer) { return; }
        InvokeRepeating("UpdatePath", 0f, .5f);
    }

    private void Awake()
    {
        //tempTarget = Instantiate(tempTargetPrefab, transform.position, transform.rotation);
    }

    void UpdatePath()
    {
        if(target == null) {  return; }
        if(seeker.IsDone())
        {
            seeker.StartPath(rb.position, target.position, OnPathComplete);
        }
    }

    void OnPathComplete(Path p)
    {
        if (!p.error)
        {
            path = p;
            currentWaypoint = 0;
        }
    }

Determines the enemies position in relation to the enemy and then decides if it wants to attack or run or patrol.

     private void FixedUpdate()
    {
        onUpdate();
    }

    public virtual void onUpdate()
    {
        if (Firepoint && target != null)
        {
            Firepoint.up = target.position - Firepoint.position;
        }
        if (!isServer) { return; } //movement will only be ran on the server while the clients recieve the data from the server.

        if (stunned) { return; }

        if (target == null && tempTarget != null)
        {
            target = tempTarget;
        }
        else if (target == null)
        {
            tempTarget = Instantiate(tempTargetPrefab, transform.position, transform.rotation);
            target = tempTarget;
        }
        if (GetComponent<Patrol>())
        {
            if (GetComponent<Patrol>().target == null)
            {
                GetComponent<Patrol>().target = tempTarget;
            }
        }

        if (path == null) { return; }
        if (currentWaypoint >= path.vectorPath.Count) { return; }

        if (currentState == EnemyStates.Patroling)
        {
            target = tempTarget;
        }

        float distanceToPlayer = 0;
        if (GetComponent<GetClosestTarget>().Target)
        {
            distanceToPlayer = Vector2.Distance(rb.position, GetComponent<GetClosestTarget>().Target.transform.position);
        }
        if (distanceToPlayer >= DistanceFromPlayer && (currentState == EnemyStates.Hunting || currentState == EnemyStates.Fleeing))
        {
            target = GetComponent<GetClosestTarget>().Target.transform;
            currentState = EnemyStates.Hunting;
        }
        else
        {
            if (runIfPlayerIsClose && distanceToPlayer < DistanceFromPlayer)
            {
                currentState = EnemyStates.Fleeing;
                if (tempTarget == null)
                {
                    tempTarget = Instantiate(tempTargetPrefab, transform.position, transform.rotation);
                }
                if (GetComponent<GetClosestTarget>().Target)
                {
                    RaycastHit2D NewPos = Physics2D.Raycast(transform.position, transform.position - GetComponent<GetClosestTarget>().Target.transform.position, runDistance, runLayer);
                    if (NewPos)
                    {
                        tempTarget.transform.position = NewPos.transform.position;
                        target = tempTarget;
                    }
                    else
                    {
                        Ray2D ray = new Ray2D(transform.position, transform.position - GetComponent<GetClosestTarget>().Target.transform.position);
                        tempTarget.transform.position = ray.GetPoint(runDistance);
                        target = tempTarget;
                    }
                }
            }
        }

        float distanceToTarget = Vector2.Distance(rb.position, target.position);
        RaycastHit2D hit = Physics2D.Raycast(transform.position, target.position - transform.position, targetTolerance, targetLayer);

        if (currentState == EnemyStates.Patroling && GetComponent<Patrol>())
        {
            if (distanceToTarget <= waypointTolerance)
            {
                GetComponent<Patrol>().FindNewTarget();
                target = tempTarget;
            }
        }

        if (distanceToTarget <= targetTolerance)
        {
            if (hit)
            {
                if (hit.collider.gameObject == target.gameObject)
                {
                    reachedEndOfPath = true;
                    canMove = false;
                }
                else
                {
                    reachedEndOfPath = false;
                    if (!waitingForReEnable)
                    {
                        canMove = true;
                    }
                }
            }
            else
            {
                reachedEndOfPath = false;
                if (!waitingForReEnable)
                {
                    canMove = true;
                }
            }
        }
        else
        {
            reachedEndOfPath = false;
            if (!waitingForReEnable)
            {
                canMove = true;
            }
        }

        if (reachedEndOfPath)
        {
            CmdReachedTarget();
        }

        Vector2 direction = ((Vector2)path.vectorPath[currentWaypoint] - rb.position).normalized;
        Vector2 force = direction * speed * Time.fixedDeltaTime;

        if (canMove)
        {
            rb.AddForce(force);
        }

        float distance = Vector2.Distance(rb.position, path.vectorPath[currentWaypoint]);

        if (distance < nextWaypointDistance)
        {
            currentWaypoint++;
        }

        PlayAnim((Vector2)target.transform.position - rb.position);
    }

Calls what it wants to do when it reaches the player and then pushes it to clients(it's only ran on the server)

    [Command(requiresAuthority = false)]
    public void CmdReachedTarget()
    {
        ServerReachedTarget();
    }

    [Server]
    public void ServerReachedTarget()
    {
        if(isServer)
        {
            RpcReachedTarget();
        }
    }

    [ClientRpc]
    public void RpcReachedTarget()
    {
        OnReachedTarget.Invoke();
    }

    public void MeleeAttack()
    {
        if(canAttack)
        {
            animator.SetTrigger("Attack1");
            canAttack = false;
            Invoke("AttackDelay", timeBetweenAttacks);
        }
    }

    public void RangedAttack()
    {
        if(canAttack)
        {
            Instantiate(projectile, Firepoint.position, Firepoint.rotation);
            canAttack = false;
            Invoke("AttackDelay", timeBetweenAttacks);
        }
    }

    public void SupportAttack()
    {
        if(canAttack)
        {
            print("Healed" + target.GetComponent<Health>().health);
            target.GetComponent<Health>().health += 25;
            canAttack = false;
            Invoke("AttackDelay", timeBetweenAttacks);
        }
    }

    public void AttackDelay()
    {
        canAttack = true;
    }

Minor states to be put in when attacked or attacking

     public void PlayAnim(Vector2 diff)
    {
        animator.SetFloat("X", diff.x);
        animator.SetFloat("Y", diff.y);
    }

    public void StopMovement(float time)
    {
        canMove = false;
        waitingForReEnable = true;
        Invoke("ReEnableMovement", time);
    }

    void ReEnableMovement()
    {
        canMove = true;
        waitingForReEnable = false;
    }

    public void StunEnemy(float time)
    {
        StopMovement(time);
        waitingForReEnable = true;
        stunned = true;
        Invoke(nameof(DisableStun), time);
    }

    void DisableStun()
    {
        stunned = false;
    }
    }

Enemy states

    public enum EnemyStates 
    {
    Hunting,
    Patroling,
    Fleeing,
    }
  
# Enemy Chase

This is the same thing as before but without the patrol state
    public class EnemyAIChase : EnemyAI
    {

    private void Awake()
    {
        currentState = EnemyStates.Hunting;
    }

    public override void onUpdate()
    {
        if (Firepoint && target != null)
        {
            Firepoint.up = target.position - Firepoint.position;
        }
        if (!isServer) { return; } //movement will only be ran on the server while the clients recieve the data from the server.

        if (stunned) { return; }
        if (path == null) { return; }
        if (currentWaypoint >= path.vectorPath.Count) { return; }

        float distanceToPlayer = 0;
        if (GetComponent<GetClosestTarget>().Target)
        {
            distanceToPlayer = Vector2.Distance(rb.position, GetComponent<GetClosestTarget>().Target.transform.position);
        }
        if (distanceToPlayer >= DistanceFromPlayer && (currentState == EnemyStates.Hunting || currentState == EnemyStates.Fleeing))
        {
            target = GetComponent<GetClosestTarget>().Target.transform;
            currentState = EnemyStates.Hunting;
        }
        else
        {
            if (runIfPlayerIsClose && distanceToPlayer < DistanceFromPlayer)
            {
                currentState = EnemyStates.Fleeing;
                if (tempTarget == null)
                {
                    tempTarget = Instantiate(tempTargetPrefab, transform.position, transform.rotation);
                }
                if (GetComponent<GetClosestTarget>().Target)
                {
                    RaycastHit2D NewPos = Physics2D.Raycast(transform.position, transform.position - GetComponent<GetClosestTarget>().Target.transform.position, runDistance, runLayer);
                    if (NewPos)
                    {
                        tempTarget.transform.position = NewPos.transform.position;
                        target = tempTarget;
                    }
                    else
                    {
                        Ray2D ray = new Ray2D(transform.position, transform.position - GetComponent<GetClosestTarget>().Target.transform.position);
                        tempTarget.transform.position = ray.GetPoint(runDistance);
                        target = tempTarget;
                    }
                }
            }
        }

        float distanceToTarget = Vector2.Distance(rb.position, target.position);
        RaycastHit2D hit = Physics2D.Raycast(transform.position, target.position - transform.position, targetTolerance, targetLayer);

        if (distanceToTarget <= targetTolerance)
        {
            if (hit)
            {
                if (hit.collider.gameObject == target.gameObject)
                {
                    reachedEndOfPath = true;
                    canMove = false;
                }
                else
                {
                    reachedEndOfPath = false;
                    if (!waitingForReEnable)
                    {
                        canMove = true;
                    }
                }
            }
            else
            {
                reachedEndOfPath = false;
                if (!waitingForReEnable)
                {
                    canMove = true;
                }
            }
        }
        else
        {
            reachedEndOfPath = false;
            if (!waitingForReEnable)
            {
                canMove = true;
            }
        }

        if (reachedEndOfPath)
        {
            CmdReachedTarget();
        }

        Vector2 direction = ((Vector2)path.vectorPath[currentWaypoint] - rb.position).normalized;
        Vector2 force = direction * speed * Time.fixedDeltaTime;

        if (canMove)
        {
            rb.AddForce(force);
        }

        float distance = Vector2.Distance(rb.position, path.vectorPath[currentWaypoint]);

        if (distance < nextWaypointDistance)
        {
            currentWaypoint++;
        }

        PlayAnim((Vector2)target.transform.position - rb.position);
    }

# Enemy Vision

This is used to see if the enemy can see the player and then sets the enemy state to reflect if it can.

    public class EnemyVision : MonoBehaviour
    {
    EnemyAI ai;

    public Transform target;

    public Collider2D HuntingSight;
    public Collider2D PatrollingSight;

Finds the EnemyAI component in the parent(this is primarily used by EnemyAI, not EnemyAIChase)

     private void Awake()
    {
        ai = GetComponentInParent<EnemyAI>();
    }

These determine if the player is within the range of the enemy

    public void OnTriggerEnter2D(Collider2D collision)
    {
        foreach (var tag in ai.GetComponent<GetClosestTarget>().TargetTags)
        {
            if(collision.gameObject.tag == tag)
            {
                target = collision.gameObject.transform;
            }
        }
    }

    public void OnTriggerExit2D(Collider2D collision)
    {
        foreach (var tag in ai.GetComponent<GetClosestTarget>().TargetTags)
        {
            if (collision.gameObject.tag == tag)
            {
                target = null;
            }
        }
    }

This casts a raycast between the player and the enemy and sees if there is anything blocking the enemies view of the player.

    public bool canSeeTarget()
    {
        if(target == null) { return false; }
        RaycastHit2D hit = Physics2D.Raycast(transform.position, target.position - transform.position, Vector3.Distance(transform.position, target.position), ai.targetLayer);
        foreach(var tag in ai.GetComponent<GetClosestTarget>().TargetTags)
        {
            if(hit)
            {
                if (hit.collider.tag == tag)
                {
                    return true;
                }
            }
        }
        return false;
    }

This method determines if the enemy can see the player and then sets the enemies state.

    public void Update()
    {
        if(canSeeTarget() && ai.currentState != EnemyStates.Fleeing && ai.currentState != EnemyStates.Hunting)
        {
            ai.currentState = EnemyStates.Hunting;
            HuntingSight.enabled = true;
            PatrollingSight.enabled = false;
        }else if(ai.currentState != EnemyStates.Fleeing && target == null)
        {
            ai.currentState = EnemyStates.Patroling;
            HuntingSight.enabled = false;
            PatrollingSight.enabled = true;
        }
        } 

# Get Closest Target

This gets every object with a tag and then returns the closest one.

    public class GetClosestTarget : MonoBehaviour
    {
    public string[] TargetTags;
    public GameObject Target;

This method resets the Target every 0.2 seconds

    void Start()
    {
        InvokeRepeating("GetClosest", 0, 2);
    }

Sets the target

    void Update()
    {
        SetTarget();
    }

Gives the target to the enemyAI assuming it is in a state where that is allowed.

    public virtual void SetTarget()
    {
        if (Target == null) { return; }
        if (GetComponent<EnemyAI>().currentState != EnemyStates.Patroling && GetComponent<EnemyAI>().currentState != EnemyStates.Fleeing)
        {
            GetComponent<EnemyAI>().target = Target.transform;
        }
    }

Finds the closest player and returns said object.

    public virtual void GetClosest()
    {
        float maxDistance = 10000;
        foreach (var tag in TargetTags)
        {
            foreach (var target in GameObject.FindGameObjectsWithTag(tag))
            {
                float Distance = Vector2.Distance(transform.position, target.transform.position);
                if(Distance < maxDistance)
                {
                    maxDistance = Distance;
                    Target = target;
                }
            }
        }
    }

# Patrol 

Sets a random position within a range as the temp target for the enemy

    public class Patrol : MonoBehaviour
    {
    public Transform target;

    public float searchRadius;

    public LayerMask targetLayers;

Sets the target

     public void FindNewTarget()
    {
        bool positionWorks = false;
        Vector3 position = Vector3.zero;
        int loops = 0;
        while(!positionWorks) 
        { 
            loops++;
            position = new Vector3(Random.Range(-searchRadius, searchRadius) + this.transform.position.x, Random.Range(-searchRadius, searchRadius) + this.transform.position.y, 0);
            float distance = Vector3.Distance(this.transform.position, position);
            RaycastHit2D ray = Physics2D.Raycast(this.transform.position, position - transform.position, distance, targetLayers);
            if(!ray)
            {
                positionWorks = true;
            }
        }
        target.position = position;
    }
