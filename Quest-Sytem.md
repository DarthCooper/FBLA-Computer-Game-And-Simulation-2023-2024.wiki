# Libraries Used

Unfortunately, I-yet again- decided to program this myself. No libraries were used because of these. May be updated to work with loot locker API later on, assuming I have time and more importantly feel like doing it. 

# Quest

This is the basic file to store our of our primitive and common data types.

    public class Quest
    {
    public QuestInfoSO info;
    public QuestState state;
    private int currentQuestStepIndex;
    private QuestStepState[] questStepStates;

    public List<QuestStep> questSteps = new List<QuestStep>();

These are the constructers. One is for creating a new quest and the other is for loading a pre saved quest data.

    public Quest(QuestInfoSO questInfo)
    {
        this.info = questInfo;
        this.state = QuestState.REQUIREMENTS_NOT_MET;
        this.currentQuestStepIndex = 0;
        this.questStepStates = new QuestStepState[info.questStepPrefabs.Length];
        this.info.previouslyLoaded = false;
        for (int i = 0; i < questStepStates.Length; i++)
        {
            questStepStates[i] = new QuestStepState();
        }
    }

    public Quest(QuestInfoSO questInfo, QuestState questState, int currentQuestStepIndex, QuestStepState[] questStepStates)
    {
        this.info = questInfo;
        this.state = questState;
        this.currentQuestStepIndex = currentQuestStepIndex;
        this.questStepStates = questStepStates;
        this.info.previouslyLoaded = true;

        if (this.questStepStates.Length != this.info.questStepPrefabs.Length)
        {
            Debug.LogWarning("Quest Step Prefabs and Quest Step States are " + "of different lengths. This indicates something changed " + "with the QuestInfo and the saved data is now out of sync. " + "Reset your data - as this might cause issues. QuestId: " + this.info.id);
        }
    }

This calls our current step index and increments it to allow the quest to instantiate the next step.

    public void MoveToNextStep()
    {
        currentQuestStepIndex++;
    }

These check and get our currentstep based on the index.

     public bool CurrentStepExists()
    {
        return(currentQuestStepIndex < info.questStepPrefabs.Length);
    }

    public QuestStep GetCurrentStep()
    {
        if(currentQuestStepIndex >= questSteps.Count)
        {
            currentQuestStepIndex = questSteps.Count - 1;
        }
        return questSteps[currentQuestStepIndex];
    }

This spawns the current quest step, and tells the journal to update it's displayed quests.

     public void InstatiateCurrentQuestStep(Transform parentTransform)
    {
        GameObject questStepPrefab = GetCurrentQuestStepPrefab();
        if (questStepPrefab != null && !QuestManager.instance.DuplicateQuestStep(questStepPrefab.GetComponent<QuestStep>()))
        {
            QuestStep questStep = Object.Instantiate<GameObject>(questStepPrefab, parentTransform).GetComponent<QuestStep>();
            questStep.InitializeQuestStep(info.id, currentQuestStepIndex, questStepStates[currentQuestStepIndex].state, this);
            questSteps.Add(questStep);
            QuestManager.instance.AddQuestStep(questStep);
            Journal.Instance.AddQuest(this);
        }
    }

This returns the current quest step

     private GameObject GetCurrentQuestStepPrefab()
    {
        GameObject questStepPrefab = null;
        if(CurrentStepExists())
        {
            questStepPrefab = info.questStepPrefabs[currentQuestStepIndex];
        }else
        {
            Debug.LogWarning("Tried to get quest step prefab, but stepINdex was out of range indicating that" + "there's no current step: QuestId=" + info.id + ", stepIndex=" + currentQuestStepIndex);
        }
        return questStepPrefab;
    }

This finds the current steps progress and then sets it to a variable. It is used for saving quest data.

     public void StoreQuestStepState(QuestStepState questStepState, int stepIndex)
    {
        if(stepIndex < questStepStates.Length)
        {
            questStepStates[stepIndex].state = questStepState.state;
        }else
        {
            Debug.LogWarning("Tried to access quest step data, but stepINdex was out of range: " + "Quest Id = " + info.id + ", Step Index = " + stepIndex);
        }
    }

This returns the stored quest data

    public QuestData GetQuestData()
    {
        return new QuestData(state, currentQuestStepIndex, questStepStates);
    }

# Quest Data

This contains basic variables that allow for easy importation to a json type file for saving and loading purposes.

    [System.Serializable]
    public class QuestData
    {
    public QuestState state;
    public int questStepIndex;
    public QuestStepState[] questStepStates;

    public QuestData(QuestState state, int questStepIndex, QuestStepState[] questStepStates)
    {
        this.state = state;
        this.questStepIndex = questStepIndex;
        this.questStepStates = questStepStates;
    }
    }

# Quest Info So

This is a scriptable object that allows for easy designation of quest variables.

    [CreateAssetMenu(fileName = "QuestInfoSO", menuName = "ScriptableObjects/QuestInfoSO", order = 1)]
    public class QuestInfoSO : ScriptableObject
    {
    [field: SerializeField] public string id { get; private set; }

    [Header("General")]
    public string displayName;

    public string questDescription;

    public bool autoEquip;

    public bool previouslyLoaded;

    [Header("Requirements")]
    public int levelRequirement;
    public QuestInfoSO[] questPrerequisites;

    [Header("Steps")]
    public GameObject[] questStepPrefabs;

    [Header("Rewards")]
    public Item[] itemRewards;

    private void OnValidate()
    {
        #if UNITY_EDITOR
        id = this.name;
        UnityEditor.EditorUtility.SetDirty(this);
        #endif
    }
    }

# Quest Manager

ohh boy, the big file has finally arrived. This file is the management system for all things quest related. It got a bit out of hand and now is over 300+ lines of code. I should have just of used loot locker. 

    public class QuestManager : MonoBehaviour, IDataPersistence
    {
    public static QuestManager instance;

    [Header("Config")]
    [SerializeField] private bool loadQuestState = true;

    private Dictionary<string, Quest> questMap;

    public List<QuestStep> steps;

    private int currentPlayerLevel = 0;

    private GameObject player;

    bool needToLoad = false;

    public static bool isServer = false;

    private void Awake()
    {
        questMap = CreateQuestMap();
        instance = this;
    }

Sets certain functions to be called or disabled following the objects life

    private void OnEnable()
    {
        Manager.Instance.questEvents.onStartQuest += StartQuest;
        Manager.Instance.questEvents.onAdvanceQuest += AdvanceQuest;
        Manager.Instance.questEvents.onFinishQuest += FinishQuest;

        Manager.Instance.questEvents.onQuestStepStateChange += QuestStepStateChange;
    }

    private void OnDisable()
    {
        Manager.Instance.questEvents.onStartQuest -= StartQuest;
        Manager.Instance.questEvents.onAdvanceQuest -= AdvanceQuest;
        Manager.Instance.questEvents.onFinishQuest -= FinishQuest;

        Manager.Instance.questEvents.onQuestStepStateChange -= QuestStepStateChange;
    }

Sets the base variables

     private void Start()
    {
        CheckToSpawnQuest(QuestState.REQUIREMENTS_NOT_MET);
        InvokeRepeating(nameof(CheckLoadData), 0.1f, 10f);
        InvokeRepeating(nameof(SetQuestsTransform), 0f, 5f);
        player = GameObject.Find("LocalGamePlayer");
        isServer = player.GetComponent<NetworkIdentity>().isServer;
    }

Checks if quests can be spawned

     public void CheckToSpawnQuest(QuestState state)
    {
        foreach (Quest quest in questMap.Values)
        {
            if (quest.state == QuestState.IN_PROGRESS)
            {
                quest.InstatiateCurrentQuestStep(this.transform);
            }
            else if(quest.state == QuestState.CAN_FINISH)
            {
                Journal.Instance.AddQuest(quest);
            }
            ChangeQuestState(quest.info.id, state);
        }
    }

    public void CheckToSpawnSpecificQuest(Quest quest, QuestState state)
    {
        if (quest.state == QuestState.IN_PROGRESS)
        {
            quest.InstatiateCurrentQuestStep(this.transform);
        }
        else if (quest.state == QuestState.CAN_FINISH)
        {
            Journal.Instance.AddQuest(quest);
        }
        ChangeQuestState(quest.info.id, state);
    }

     private bool CheckRequirementsMet(Quest quest)
    {
        bool meetsRequirements = true;
        //if(currentPlayerLevel < quest.info.levelRequirement)
        //{
        //    meetsRequirements = false;
        //}

        foreach (QuestInfoSO prerequisiteQuestInfo in quest.info.questPrerequisites)
        {
            if(GetQuestById(prerequisiteQuestInfo.id).state != QuestState.FINISHED)
            {
                meetsRequirements = false;
            }
        }

        return meetsRequirements;
    }

Changes the quest state based on an enum

    private void ChangeQuestState(string id, QuestState state)
    {
        Quest quest = GetQuestById(id);
        Manager.Instance.questEvents.QuestStateChange(quest, state);
    }
