# Libraries Used
Used Mirror to sync player movement and inputs across the server. Used Unity Input Manager asset to get user input in a way that actually made this harder to program.

#Player Controller

This method sets up all of the variables for our player.

    public class PlayerMovementController : NetworkBehaviour, IDataPersistence
    {
    Vector2 movement = Vector2.zero;
    Vector2 lastMovement = Vector2.zero;
    Rigidbody2D rb;
    Animator animator;

    public bool aiming;
    bool canChangeAim = true;

    public bool sprinting;

    public float speed = 1f;
    public float aimingSpeed;
    public float runSpeed;
    public GameObject PlayerModel;

    public bool canMove = true;

    public bool beingKnockedBack;

    public bool desiredDash;

    public float dashTime = 0.5f;
    public float dashSpeed;
    bool canDash = true;

    public float TimeBetweenDashes = 1f;

    public GameObject attackSprite;

This method disables the players graphics and get's the physics manager (rb) and the animator (animator) from the player GameObject.

    private void Awake()
    {
        PlayerModel.SetActive(false);
        rb = GetComponent<Rigidbody2D>();
        animator = GetComponent<Animator>();
    }

This method is called when the game is being loaded, it ensures that player isn't attacking, makes sure that the time scale is 1 and that the player is in it's last saved position

    public void LoadData(GameData data)
    {
        attackSprite.SetActive(false);
        Time.timeScale = 1f;
        this.transform.position = data.playerPosition;
    }

This method is called when the game is being saved, it makes sure that the scene can be saved and then saves it's position while making sure the player isn't attacking and that the time scale is equal to 1.

    public void SaveData(ref GameData data)
    {
        if(Manager.Instance.settings.isSavable)
        {
            attackSprite.SetActive(false);
            Time.timeScale = 1f;
            if (!isOwned) { return; }
            data.playerPosition = this.transform.position;
        }
    }

This method ensures the input being called is from the local player and sets the players graphics to enabled if the scene settings allow that.

    private void FixedUpdate()
    {
        if(Manager.Instance.settings.isPlayable)
        {
            if(PlayerModel.activeSelf == false)
            {
                PlayerModel.SetActive(true);
            }

            if(isOwned)
            {
                if(desiredDash)
                {
                    Dash();
                }
                Movement();
            }
        }else if(Manager.Instance.settings.Minigame)
        {

        }else
        {
            if(PlayerModel.activeSelf == true)
            {
                PlayerModel.SetActive(false);
            }
        }

        if(Manager.Instance.settings.Minigame)
        {
            if(isOwned)
            {
                Movement();
            }
            if(PlayerModel.activeSelf == false)
            {
                PlayerModel.SetActive(true);
            }
        }
    }

This method is called by Unity's input manager when the player clicks a button registered as move. It sets the movement vector to the input.

    public void OnMove(InputAction.CallbackContext context)
    {
        if(isOwned)
        {
            if(!Manager.Instance.AllowMovement) { return; }
            movement = context.ReadValue<Vector2>().normalized;
            if(movement != Vector2.zero )
            {
                lastMovement = movement;
            }
        }
    }

This method is called when the player hits the dash button and tells the script that the player wants to dash

    public void OnDash(InputAction.CallbackContext context)
    {
        if(canDash)
        {
            if (!Manager.Instance.AllowOtherInput) { return; }
            desiredDash |= context.ReadValueAsButton();
        }
    }

This method ensures the player isn't running if the player hits aim and then tells the script that the player wants to aim.

    public void OnAim(InputAction.CallbackContext context)
    {
        if(context.ReadValueAsButton() && canChangeAim)
        {
            if (!Manager.Instance.AllowOtherInput) { return; }
            aiming = !aiming;
            if(aiming && sprinting)
            {
                sprinting = false;
            } 
            canChangeAim = false;
            Invoke("ChangeAim", 0.2f);
        }
    }

This methods tells the script if the player has clicked the sprint button and if so to stop aiming.

     public void OnSprint(InputAction.CallbackContext context)
    {
        if (!Manager.Instance.AllowMovement) { return; }
        sprinting = context.ReadValueAsButton();
        if(sprinting && aiming)
        {
            aiming = false;
        }
    }

This is so the player can't switch between aiming in under a second. Exciting I know...

    public void ChangeAim()
    {
        canChangeAim = true;
    }

This tells the animator the players current vector and which animation to player.

    public void PlayAnim(Vector2 direction)
    {
        animator.SetFloat("X", direction.x);
        animator.SetFloat("Y", direction.y);
    }

This method ensures the player can move and then adds a vector to their velocity while fitting within each frame.

   public void Movement()
    {
        if(canMove)
        {
            var currentSpeed = speed;
            if(movement != Vector2.zero && !aiming)
            {
                if(sprinting && GetComponent<PlayerStats>().stamina > 0.5f)
                {
                    GetComponent<PlayerStats>().spendStamina(0.5f);
                    currentSpeed = runSpeed;
                }
                PlayAnim(lastMovement);

            }else if(aiming)
            {
                currentSpeed = aimingSpeed;
                Vector3 pos = Camera.main.ScreenToWorldPoint(Mouse.current.position.ReadValue());
                PlayAnim(pos - transform.position);
            }
            rb.velocity = movement * currentSpeed * Time.fixedDeltaTime;
        }
    }

A perfect example of shitty code. This makes the player take knockback in a desired direction and just doesn't deal the damage it's supposed to.

    public void Dash()
    {
        if(GetComponent<PlayerStats>().stamina > 25)
        {
            desiredDash = false;
            canDash = false;
            GetComponent<Health>().TakeKnockback(dashTime, lastMovement * dashSpeed);
            GetComponent<PlayerStats>().spendStamina(25f);
            Invoke("ReEnableCanDash", TimeBetweenDashes);
        }
    }

Simple methods to renable bools that prevent the player from doni

    public void ReEnableCanDash()
    {
        canDash = true;
    }

    public void disableMovement(float time)
    {
        canMove = false;
        Invoke("ReEnableMovement", time);
    }

    void ReEnableMovement()
    {
        canMove = true;
    }

