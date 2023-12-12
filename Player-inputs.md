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

# Player Interact script
This script determines if the player is interacting with an object. It also displays user UI based on user input and whether they are interacting. 

    public class PlayerInteract : NetworkBehaviour
    {
    public bool interact;

    float mouse = 0;

    public bool InventoryOpen = false;
    public GameObject inventory;
    bool canOpenInventory = false;

    public bool JournalOpen = false;
    public GameObject journal;
    bool canOpenJournal = false;

    public bool reading = false;
    public GameObject readingPage;
    bool canRead = false;
    public string message;

    public bool speaking = false;
    public GameObject dialoguePage;
    public string speechMessage;

    public bool shopOpen = false;
    public GameObject shop;
    bool canOpenShop = false;

    public bool PauseMenuOpen = false;
    public GameObject pauseMenu;
    bool canPause = false;

    public List<Interactable> interactables = new List<Interactable>();
    public Interactable interactable;

    public bool computerOpen = false;

    public bool[] Canvases = new bool[6];

These methods get user input and display the corresponding canvas object.

    public void OnInteract(InputAction.CallbackContext context)
    {
        if(Manager.Instance.AllowInteract)
        {
            interact = context.ReadValueAsButton();
        }
    }

    public void OnInventory(InputAction.CallbackContext context)
    {
        if (context.ReadValueAsButton() && !canOpenInventory)
        {
            InventoryOpen = !InventoryOpen;
        }
        canOpenInventory = context.ReadValueAsButton();
    }

    public void OnJournal(InputAction.CallbackContext context)
    {
        if (context.ReadValueAsButton() && !canOpenJournal)
        {
            JournalOpen = !JournalOpen;
        }
        canOpenJournal = context.ReadValueAsButton();
    }

    public void OnPause(InputAction.CallbackContext context)
    {
        if (context.ReadValueAsButton() && !canPause)
        {
            PauseMenuOpen = !PauseMenuOpen;
        }
        canPause = context.ReadValueAsButton();
    }

These methods display the canvas objects based on interaction or NPCs

    public void Read(string message)
    {
        if (!canRead)
        {
            reading = !reading;
        }
        this.message = message;
        canRead = true;
    }

    public void Speak(string messsage)
    {
        speaking = !speaking;
        this.speechMessage = messsage;
    }

    public void Shop()
    {
        if (!canOpenShop)
        {
            shopOpen = !shopOpen;
        }
        canOpenShop = true;
    }

These make sure users can't spam the canvases

    public void ResetCanRead()
    {
        canRead = false;
    }

    public void ResetCanOpenShop()
    {
        canOpenShop = false;
    }

These are for interaction. They determine what objects are in range of the player and allows the player to cycle through items on the ground.

    public void OnMouseScroll(InputAction.CallbackContext context)
    {
        mouse += context.ReadValue<Vector2>().normalized.y;
    }

    private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.gameObject.GetComponent<Interactable>() != null)
        {
            interactables.Add(collision.gameObject.GetComponent<Interactable>());
        }
    }
    private void OnTriggerExit2D(Collider2D collision)
    {
        if (collision.gameObject.GetComponent<Interactable>() != null)
        {
            interactables.Remove(collision.gameObject.GetComponent<Interactable>());
            collision.gameObject.GetComponent<Interactable>().ChangeSelectableView(false);
        }
    }

These make sure that the corresponding canvas object exists and is set. If not, it sets the canvas object.

    public void CheckInventory()
    {
        while (inventory == null || inventory.name != "PlayerMenu")
        {
            SetInventory();
        }
        EnableDisableInventory();
        if (!InventoryOpen)
        {
            Inventory.Instance.ClostSlotOptions();
        }
    }

    public void CheckJournal()
    {
        while (journal == null || journal.name != "PlayerJournal")
        {
            SetJournal();
        }
        EnableDisableJournal();
    }

    public void CheckReading()
    {
        while (readingPage == null || readingPage.name != "Sign")
        {
            SetReadingPage();
        }
        EnableDisableRead();
    }

    public void CheckDialogue()
    {
        while(dialoguePage == null || dialoguePage.name != "SpeechBox")
        {
            SetDialoguePage();
        }
        EnableDisableDialogue();
    }

    public void CheckShop()
    {
        while (shop == null || shop.name != "PlayerShop")
        {
            SetShop();
        }
        EnableDisableShop();
    }

    public void CheckPauseMenu()
    {
        while (pauseMenu == null || pauseMenu.name != "PauseMenu")
        {
            SetPauseMenu();
        }
        EnableDisablePauseMenu();
    }

These find the corresponding canvas object and then enables/disables the visuals based on user input or environmental input.

  public void SetInventory()
    {
        if (!inventory && Manager.Instance.settings.isPlayable)
        {
            inventory = GameObject.Find("Canvas");
            if (inventory)
            {
                inventory = inventory.transform.Find("Menu").gameObject;
                if (inventory)
                {
                    inventory = inventory.transform.Find("PlayerMenu").gameObject;
                }
            }
        }
    }

    public void EnableDisableInventory()
    {
        foreach (var image in inventory.GetComponentsInChildren<Image>())
        {
            if (!image.gameObject.GetComponentInParent<SlotOptions>())
            {
                if (image.isActiveAndEnabled != InventoryOpen)
                {
                    image.enabled = InventoryOpen;
                }
            }
        }
        foreach (var image in inventory.GetComponentsInChildren<RawImage>())
        {
            if (!image.gameObject.GetComponentInParent<SlotOptions>())
            {
                if (image.isActiveAndEnabled != InventoryOpen)
                {
                    image.enabled = InventoryOpen;
                }
            }
        }
        foreach (var text in inventory.GetComponentsInChildren<TMP_Text>())
        {
            if (!text.gameObject.GetComponentInParent<SlotOptions>())
            {
                if (text.isActiveAndEnabled != InventoryOpen)
                {
                    text.enabled = InventoryOpen;
                }
            }
        }
    }

    public void EnableDisableJournal()
    {
        foreach (var image in journal.GetComponentsInChildren<Image>())
        {
            image.enabled = JournalOpen;
        }
        foreach (var image in journal.GetComponentsInChildren<RawImage>())
        {
            image.enabled = JournalOpen;
        }
        foreach (var text in journal.GetComponentsInChildren<TMP_Text>())
        {
            text.enabled = JournalOpen;
        }
    }

    public void SetJournal()
    {
        if (!journal && Manager.Instance.settings.isPlayable)
        {
            journal = GameObject.Find("Canvas");
            if (journal)
            {
                journal = journal.transform.Find("Journal").gameObject;
                if (journal)
                {
                    journal = journal.transform.Find("PlayerJournal").gameObject;
                }
            }
        }
    }

    public void SetPauseMenu()
    {
        if (!pauseMenu && Manager.Instance.settings.isPlayable)
        {
            pauseMenu = GameObject.Find("Canvas");
            if (pauseMenu)
            {
                pauseMenu = pauseMenu.transform.Find("PauseMenu").gameObject;
            }
        }
    }

    public void EnableDisablePauseMenu()
    {
        foreach (var image in pauseMenu.GetComponentsInChildren<Image>())
        {
            image.enabled = PauseMenuOpen;
        }
        foreach (var image in pauseMenu.GetComponentsInChildren<RawImage>())
        {
            image.enabled = PauseMenuOpen;
        }
        foreach (var text in pauseMenu.GetComponentsInChildren<TMP_Text>())
        {
            text.enabled = PauseMenuOpen;
        }
    }

    public void EnableDisableRead()
    {
        if (reading && readingPage)
        {
            readingPage.GetComponentInParent<ReadPage>().SetMessage(message);
        } else if (readingPage)
        {
            readingPage.GetComponentInParent<ReadPage>().SetMessage("");
        }
        foreach (var image in readingPage.GetComponentsInChildren<Image>())
        {
            image.enabled = reading;
        }
        foreach (var image in readingPage.GetComponentsInChildren<RawImage>())
        {
            image.enabled = reading;
        }
        foreach (var text in readingPage.GetComponentsInChildren<TMP_Text>())
        {
            text.enabled = reading;
        }
    }

    public void EnableDisableShop()
    {
        foreach (var image in shop.GetComponentsInChildren<Image>())
        {
            image.enabled = shopOpen;
        }
        foreach (var image in shop.GetComponentsInChildren<RawImage>())
        {
            image.enabled = shopOpen;
        }
        foreach (var text in shop.GetComponentsInChildren<TMP_Text>())
        {
            text.enabled = shopOpen;
        }
    }

    public void SetReadingPage()
    {
        if (!readingPage && Manager.Instance.settings.isPlayable)
        {
            readingPage = GameObject.Find("Canvas");
            if (readingPage)
            {
                readingPage = readingPage.transform.Find("Readable").gameObject;
                if (readingPage)
                {
                    readingPage = readingPage.transform.Find("Sign").gameObject;
                }
            }
        }
    }

    public void SetDialoguePage()
    {
        if(!dialoguePage && Manager.Instance.settings.isPlayable)
        {
            dialoguePage = GameObject.Find("Canvas");
            if(dialoguePage)
            {
                dialoguePage = dialoguePage.transform.Find("Dialogue").gameObject;
                if(dialoguePage)
                {
                    dialoguePage = dialoguePage.transform.Find("SpeechBox").gameObject;
                }
            }
        }
    }

    public void EnableDisableDialogue()
    {
        if (speaking && dialoguePage)
        {
            dialoguePage.GetComponentInParent<DialoguePage>().SetMessage(speechMessage);
        }
        foreach (var image in dialoguePage.GetComponentsInChildren<Image>())
        {
            image.enabled = speaking;
        }
        foreach (var image in dialoguePage.GetComponentsInChildren<RawImage>())
        {
            image.enabled = speaking;
        }
        foreach (var text in dialoguePage.GetComponentsInChildren<TMP_Text>())
        {
            text.enabled = speaking;
        }
    }

    public void SetShop()
    {
        if(!shop && Manager.Instance.settings.isPlayable)
        {
            shop = GameObject.Find("Canvas");
            if(shop)
            {
                shop = shop.transform.Find("Shop").gameObject;
                if(shop)
                {
                    shop = shop.transform.Find("PlayerShop").gameObject;
                }
            }
        }
    }

This, quite simply, calls the above methods based on whether variables are null.

    private void Update()
    {
        if (!isOwned)
        {
            return;
        }
        SetInventory();
        SetJournal();
        SetReadingPage();
        SetPauseMenu();
        SetDialoguePage();
        SetShop();
        if (interactables.Count > 0)
        {
            interactable = interactables[Mathf.Abs((int)mouse) % interactables.Count];
            interactable.ChangeSelectableView(true);
        }
        else
        {
            interactable = null;
        }
        foreach(var interactable in interactables)
        {
            if(interactable != this.interactable)
            {
                interactable.ChangeSelectableView(false);
            }
        }
        if (interact && interactable)
        {
            if(!interactable.beenInteractedWith)
            {
                interactable.Interact(this.gameObject);
            }
        }else if(!interact && interactable)
        {
            interactable.EndInteract();
        }
        if(inventory)
        {
            CheckInventory();
        }
        if(journal)
        {
            CheckJournal();
        }
        if(readingPage)
        {
            CheckReading();
        }
        if(pauseMenu)
        {
            CheckPauseMenu();
        }
        if(shop)
        {
            CheckShop();
        }
        if(dialoguePage)
        {
            CheckDialogue();
        }
        bool AllowInteract = true;
        bool AllowMove = true;
        bool AllowOther = true;
        if(!Manager.Instance.settings.Minigame)
        {
            if(Canvases.Length != 6)
            {
                Canvases = new bool[6];
            }
            Canvases[0] = InventoryOpen;
            Canvases[1] = JournalOpen;
            Canvases[2] = reading;
            Canvases[3] = PauseMenuOpen;
            Canvases[4] = shopOpen;
            Canvases[5] = speaking;
            AllowInteract = true;
            AllowMove = true;
            AllowOther = false;
        }
        else
        {
            if(Canvases.Length > 1)
            {
                Canvases = new bool[1];
            }
            Canvases[0] = computerOpen;
            AllowInteract = false;
            AllowMove = false;
            AllowOther = false;
        }
        Manager.Instance.CurrentLoadedCanvasSheet(Canvases, AllowMove, AllowInteract, AllowOther);
    }
