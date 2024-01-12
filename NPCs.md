# Libraries Used
Most of this was made by me, however mirror and fizzy Steamworks were used to sync positions, inputs, states, etc. over the network. A* was also used as the pathfinding algorithm while the NPC moved.

# How it works
This is a good system that isn't quite as effective because of my spaghetti code. The base NPC runs off of a basic state machine. It has an array of prefabs known as states that it then runs and waits for the signal to move on. It's simple but is widely applicable. I really only use one NPC as I was lazy, but they can interact with each other pretty well, especially if you use a quest to determine when it runs or create a specific state.

# NPC
Sets up all the variables and inserts a value to the ones that are possible on the scene load.

    public class NPC : NetworkBehaviour
    {
    public string NPCName;

    public string[] prerequisites; 

    public NPCStep[] steps;

    [SyncVar(hook = nameof(SyncStep))]public int currentStepIndex = 0;

    public NPCStep currentStep;

    Seeker seeker;
    Rigidbody2D rb;

    public bool canMove = false;

    public Transform target;

    public float speed = 200f;
    public float nextWaypointDistance = 3f;

    Path path;
    int currentWaypoint = 0;
    public bool reachedEndOfPath = false;

    public float targetTolerance = 1f;

    public Transform[] waypoints;

    public UnityEvent OnFinishSteps;

    public QuestPoint quest;

    [HideInInspector]public bool canRun = true;

    bool Finished = true;

    public bool disabled = false;

    public Animator bodyAnimator;

    bool facingLeft;

    public GameObject graphics;

    void Start()
    {
        seeker = GetComponent<Seeker>();
        rb = GetComponent<Rigidbody2D>();

        quest = GetComponent<QuestPoint>();

        for (int i = 0; i < steps.Length; i++)
        {
            steps[i].index = i;
        }
        if (!isServer) { return; }
        InvokeRepeating("UpdatePath", 0f, .5f);
    }

Updates the path every half second, and asks the seeker if the agent is in range of the nearest vector point on the path.

    void UpdatePath()
    {
        if (target == null) { return; }
        if (seeker.IsDone())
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

Moves the enemy if it can move and checks what step the npc is on for syncing purposes. If the clients/servers are out of sync then this will bring the clients up to the servers step.

     private void Update()
    {
        move();
        CheckIfOnStep();
        if (currentStepIndex >= steps.Length && currentStep == null)
        {
            OnFinishSteps.Invoke();
            NPCManager.CompleteNPC(NPCName);
        }
    }

    public void CheckIfOnStep()
    {
        if(currentStep == null) { return; }
        if (currentStep.index < currentStepIndex)
        {
            LocallyEndStep();
        }
    }

    private void Awake()
    {
        checkIfRequirementsMet();
    }

    public void move()
    {
        if (path == null) { return; }
        if (currentWaypoint >= path.vectorPath.Count) { return; }
        if (target == null) { return; }
        Vector2 direction = ((Vector2)path.vectorPath[currentWaypoint] - rb.position).normalized;
        Vector2 force = direction * speed * Time.fixedDeltaTime;


        float distance = Vector2.Distance(rb.position, path.vectorPath[currentWaypoint]);

        if (distance < nextWaypointDistance)
        {
            currentWaypoint++;
        }
        if (canMove)
        {
            Vector2 difference = target.position - this.transform.position;
            if (difference.x < 0 && !facingLeft)
            {
                facingLeft = true;
                graphics.transform.localScale = new Vector3(graphics.transform.localScale.x * -1, graphics.transform.localScale.y, graphics.transform.localScale.z);
            }else if(difference.x >= 0 && facingLeft)
            {
                facingLeft = false;
                foreach (SpriteRenderer renderer in GetComponentsInChildren<SpriteRenderer>())
                {
                    graphics.transform.localScale = new Vector3(1, graphics.transform.localScale.y, graphics.transform.localScale.z * -1);
                }
            }

            bodyAnimator.SetBool("Walking", true);
            rb.AddForce(force);

            float distToTarget = Vector2.Distance(rb.position, target.position);
            if (distToTarget <= targetTolerance)
            {
                if(currentStepIndex >= steps.Length)
                {
                    StopMovement();
                }else
                {
                    EndStep();
                }
            }
        }else
        {
            bodyAnimator.SetBool("Walking", false);
        }

    }

Checks if the npc can run as some npcs require other npcs to finish their task before them.

    public bool checkIfRequirementsMet()
    {
        foreach (var pre in prerequisites)
        {
            if (NPCManager.NPCsCompleted.ContainsKey(pre))
            {
                if (!NPCManager.NPCsCompleted[pre])
                {
                    DisableOnFinish();
                    return false;
                }
                else
                {
                    EnableOnFinish();
                }
            }
            else
            {
                DisableOnFinish();
                return false;
            }
        }
        return true;
    }

Runs the step over the server on both the server and clients.

    public void ExecuteStep()
    {
        CmdExecuteStep();
    }

    [Command(requiresAuthority = false)]
    public void CmdExecuteStep()
    {
        if(isServer)
        {
            ServerExecuteStep();
        }
    }

    [Server]
    public void ServerExecuteStep()
    {
        RpcExecuteStep();
    }

    [ClientRpc]
    public void RpcExecuteStep()
    {
        if (!Finished)
        {
            return;
        }
        Finished = false;
        if (!checkIfRequirementsMet()) { return; }
        if (!canRun) { return; }
        if (currentStep)
        {
            Destroy(currentStep.gameObject);
        }
        if (currentStepIndex < steps.Length)
        {
            InsatiateStep(steps[currentStepIndex]);
            currentStep.Execute();
        }
    }

    public void InsatiateStep(NPCStep step)
    {
        currentStep = Instantiate(step);
        currentStep.transform.parent = this.transform;
        currentStep.SetNpc(this);
    }

This is called by the step to tell the npc to move on to the next step.

    public void EndStep()
    {
        if(isServer)
        {
            RpcEndStep();
        }
    }

Syncs the change in step over the server

    [Command(requiresAuthority = false)]
    public void CmdChangeStep()
    {
        ChangeCurrentStep(currentStepIndex, currentStepIndex++);
    }

    public void ChangeCurrentStep(int oldValue, int newValue)
    {
        if(Finished) { return; }
        Finished = true;
        Invoke(nameof(ResetFinish), 1f);
        currentStepIndex = newValue;
        if (currentStepIndex >= steps.Length)
        {
            OnFinishSteps.Invoke();
            NPCManager.CompleteNPC(NPCName);
        }
        ExecuteStep();
    }

     public void ResetFinish()
    {
        Finished = false;
    }

    [Command(requiresAuthority = false)]
    public void CmdEndStep()
    {
        if(isServer)
        {
            ServerEndStep();
        }
    }

    [Server]
    public void ServerEndStep()
    {
        RpcEndStep();
    }

    [ClientRpc(includeOwner = true)]
    public void RpcEndStep()
    {
        if (Finished)
        {
            return;
        }
        Finished = true;
        currentStepIndex++;
        if (currentStepIndex >= steps.Length)
        {
            OnFinishSteps.Invoke();
            NPCManager.CompleteNPC(NPCName);
        }
        ExecuteStep();
    }

Is called to bring the clients up to the same step as the server.

    public void LocallyEndStep()
    {
        if(isServer) { return; }
        if (Finished)
        {
            return;
        }
        Finished = true;
        if (currentStepIndex >= steps.Length)
        {
            OnFinishSteps.Invoke();
            NPCManager.CompleteNPC(NPCName);
        }
        ExecuteStep();
    }

Used to interact with the dialogue canvas

    public void DisplayText(string text, string speaker)
    {
        GameObject.Find("LocalGamePlayer").GetComponent<PlayerInteract>().Speak(text, speaker, this);
    }

    public void HideText()
    {
        GameObject.Find("LocalGamePlayer").GetComponent<PlayerInteract>().Speak("", "", null);
    }


Hook variable for syncing

    public void SyncStep(int oldValue, int newValue)
    {
        if(currentStepIndex < newValue)
        {
            EndStep();
        }
    }

Called to start and stop movement

    public void StartMovement(string targetName)
    {
        foreach(Transform waypoint in waypoints)
        {
            if(waypoint.name == targetName)
            {
                target = waypoint; 
                break;
            }
        }
        canMove = true;
    }

    public void StopMovement()
    {
        canMove = false;
        rb.velocity = Vector3.zero;
    }

Change if the npc is finished. Used for the save system

    public void DisableOnFinish()
    {
        canRun = false;
        foreach(var component in GetComponentsInChildren<SpriteRenderer>())
        {
            component.enabled = false;
        }
        foreach (var component in GetComponentsInChildren<Collider2D>())
        {
            component.enabled = false;
        }
        disabled = true;
    }

    public void EnableOnFinish()
    {
        canRun = true;
        foreach (var component in GetComponentsInChildren<SpriteRenderer>())
        {
            component.enabled = true;
        }
        foreach (var component in GetComponentsInChildren<Collider2D>())
        {
            component.enabled = true;
        }
        disabled = false;
    }

# NPC Step
This is the npc step that works with the npc state machine. You use inheritance of this script to create new steps

    public class NPCStep : MonoBehaviour
    {
    public int index;

    public NPC npc = null;

    public void SetNpc(NPC npc)
    {
        this.npc = npc;
    }

    public virtual void Execute()
    {

    }

    public virtual void Finish()
    {

    }
    }