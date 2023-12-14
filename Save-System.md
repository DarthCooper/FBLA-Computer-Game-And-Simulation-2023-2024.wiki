# Libraries Used
Unfortunately I decided to program this myself. That may have been a mistake.

# Data Persistence Manager

This is the manager where everything is ran through if you want to save or load something.

    public class DataPersistenceManager : MonoBehaviour
    {
    [Header("File Storage Config")]
    [SerializeField] private string fileName;
    [SerializeField] private bool useEncryption;

    private GameData gameData;
    public List<IDataPersistence> dataPersistenceObjects = new List<IDataPersistence>();
    private FileDataHandler dataHandler;

    private string selectedProfileId = "";

    public static DataPersistenceManager instance { get; private set; }

Creates an Instance, and a FileDataHandler while finding the most recent save. It also sets the game up to save every 10 minutes.
    private void Awake()
    {
        if(instance != null)
        {
            Debug.LogError("Found more than one Data Persistence Manager in the scene. Destroying the newest one");
            Destroy(this.gameObject);
            return;
        }
        instance = this;
        DontDestroyOnLoad(gameObject);

        this.dataHandler = new FileDataHandler(Application.persistentDataPath, fileName, useEncryption);

        this.selectedProfileId = dataHandler.GetMostRecentlyUpdatedProfileId();

        InvokeRepeating(nameof(SaveGame), 600f, 600f);
    }

Tells the scene Manager to call certain methods when the scene is either loaded or unloaded

     private void OnEnable()
    {
        SceneManager.sceneLoaded += OnSceneLoaded;
        SceneManager.sceneUnloaded += OnSceneUnloaded;
    }

    private void OnDisable()
    {
        SceneManager.sceneLoaded -= OnSceneLoaded;
        SceneManager.sceneUnloaded -= OnSceneUnloaded;
    }

    public void OnSceneLoaded(Scene scene, LoadSceneMode mode)
    {
        Invoke(nameof(LoadOnSceneChange), 0.1f);   
    }

Loads on a scene change and save when a scene is closed.

    public void LoadOnSceneChange()
    {
        this.dataPersistenceObjects = FindAllDataPersistenceObjects();
        print(dataPersistenceObjects.Count);
        LoadGame();
    }

    public void OnSceneUnloaded(Scene scene)
    {
        SaveGame();
    }

Changes the selected profile

    public void ChangeSelectedProfileId(string newProfileId)
    {
        this.selectedProfileId = newProfileId;
        LoadGame();
    }

Resets the save data

     public void NewGame()
    {
        this.gameData = new GameData();
    }

Gets the data from the data handler and calls the load method on every object implementing that interface

     public void LoadGame()
    {
        this.gameData = dataHandler.Load(selectedProfileId);

        if(this.gameData == null)
        {
            Debug.Log("No data was found. A New Game needs to be started before data can be loaded");
            return;
        }
        foreach (IDataPersistence dataPersistenceObj in dataPersistenceObjects)
        {
            dataPersistenceObj.LoadData(gameData);
        }

    }

Deletes save data

     public void DeleteSave()
    {
        dataHandler.DeleteSave(selectedProfileId);
    }

Finds everyobject that needs to be saved and then calls that interface

     public void SaveGame()
    {
        if(this.gameData == null)
        {
            Debug.LogWarning("No data was found. A New Game needs to be started before data can be saved.");
            return;
        }
        this.dataPersistenceObjects = FindAllDataPersistenceObjects();
        foreach (IDataPersistence dataPersistenceObj in dataPersistenceObjects)
        {
            dataPersistenceObj.SaveData(ref gameData);
        }

        this.gameData.lastUpdated = System.DateTime.Now.ToBinary();

        dataHandler.Save(gameData, selectedProfileId);
    }

Saves the game when the application is closed

    private void OnApplicationQuit()
    {
        SaveGame();
    }

Finds all objects that can be saved

    private List<IDataPersistence> FindAllDataPersistenceObjects()
    {
        IEnumerable<IDataPersistence> dataPersistenceObjects = FindObjectsOfType<MonoBehaviour>().OfType<IDataPersistence>();
        dataPersistenceObjects.Concat(FindObjectsOfType<NetworkBehaviour>().OfType<IDataPersistence>());
        return new List<IDataPersistence>(dataPersistenceObjects);
    }

Returns all save files

     public Dictionary<string, GameData> GetAllProfilesGameData()
    {
        return dataHandler.LoadAllProfiles();
    }

# File Data Handler

Converts each file into a json

public class FileDataHandler
{
    private string dataDirPath = "";
    private string dataFileName = "";

    private bool useEncryption = false;

    private readonly string encryptionCodeWord = "word";

Sets the file positions

     public FileDataHandler(string dataDirPath, string dataFileName, bool useEncryption)
    {
        this.dataDirPath = dataDirPath;
        this.dataFileName = dataFileName;
        this.useEncryption = useEncryption;
    }

Finds the files at the designated location and then returns the unencrypted files

    public GameData Load(string profileId)
    {
        if(profileId == null)
        {
            return null;
        }
        string fullPath = Path.Combine(dataDirPath, profileId ,dataFileName);
        GameData loadedData = null;
        if (File.Exists(fullPath))
        {
            try
            {
                string dataToLoad = "";
                using (FileStream stream = new FileStream(fullPath, FileMode.Open))
                {
                    using (StreamReader reader = new StreamReader(stream))
                    {
                        dataToLoad = reader.ReadToEnd();
                    }
                }

                if(useEncryption)
                {
                    dataToLoad = EncryptDecrypt(dataToLoad);
                }

                loadedData = JsonUtility.FromJson<GameData>(dataToLoad);
            }
            catch (Exception e)
            {
                Debug.LogError("Error occured when trying to load data from file: " + fullPath + "\n" + e);
            }
        }
        return loadedData;
    }

Converts every data type to a Json and then puts that into a .txt file

    public void Save(GameData data, string profileId)
    {
        if(profileId == null)
        {
            return;
        }

        string fullPath = Path.Combine(dataDirPath, profileId ,dataFileName);
        try
        {
            Directory.CreateDirectory(Path.GetDirectoryName(fullPath));

            string dataToStore = JsonUtility.ToJson(data, true);

            if(useEncryption)
            {
                dataToStore = EncryptDecrypt(dataToStore);
            }

            using (FileStream stream = new FileStream(fullPath, FileMode.Create))
            {
                using (StreamWriter writer = new StreamWriter(stream))
                {
                    writer.Write(dataToStore);
                }
            }
        }
        catch (Exception e)
        {
            Debug.LogError("Error occured when trying to save data to file: " + fullPath + "\n" + e);
        }
    }

Deletes the save found at a selected position

     public void DeleteSave(string profileId)
    {
        if(profileId == null)
        {
            return;
        }
        string fullPath = Path.Combine(dataDirPath, profileId ,dataFileName);
        try
        {
            Directory.Delete(fullPath);
        }
        catch(Exception e)
        {
            Debug.LogError("Error occured when trying to delete data from file: " + fullPath + "\n" + e);
        }
    }

Loads the data per each profile

    public Dictionary<string, GameData> LoadAllProfiles()
    {
        Dictionary<string, GameData> profileDictionary = new Dictionary<string, GameData>();
        IEnumerable<DirectoryInfo> dirInfos = new DirectoryInfo(dataDirPath).EnumerateDirectories();
        foreach (DirectoryInfo dirInfo in dirInfos)
        {
            string profileId = dirInfo.Name;

            string fullPath = Path.Combine(dataDirPath, profileId, dataFileName);
            if(!File.Exists(fullPath))
            {
                Debug.LogWarning("Skipping directory when loading all profiles becasue it does not contain data: " + profileId);
                continue;
            }

            GameData profileData = Load(profileId);

            if(profileData != null)
            {
                profileDictionary.Add(profileId, profileData);
            }else
            {
                Debug.LogError("Tried to load profile but something went wrong. ProfileId: " + profileId);
            }
        }

        return profileDictionary;
    }

Finds the file that was last updated by comparing the last time it was saved to the current date.

     public string GetMostRecentlyUpdatedProfileId()
    {
        string mostRecentProfileId = null;

        Dictionary<string, GameData> profilesGameData = LoadAllProfiles();
        foreach(KeyValuePair<string, GameData> pair in profilesGameData)
        {
            string profileId = pair.Key;
            GameData gameData = pair.Value;

            if(gameData == null)
            {
                continue;
            }

            if(mostRecentProfileId == null)
            {
                mostRecentProfileId = profileId;
            }else
            {
                DateTime mostRecentTime = DateTime.FromBinary(profilesGameData[mostRecentProfileId].lastUpdated);
                DateTime newDateTime = DateTime.FromBinary(gameData.lastUpdated);

                if(newDateTime > mostRecentTime)
                {
                    mostRecentProfileId = profileId;
                }
            }
        }
        return mostRecentProfileId;
    }

Uses XOR Encryption to encrypt the data(unnecessary but fun to program)

    private string EncryptDecrypt(string data)
    {
        string modifiedData = "";
        for (int i = 0; i < data.Length; i++) 
        {
            modifiedData += (char)(data[i] ^ encryptionCodeWord[i % encryptionCodeWord.Length]);
        }
        return modifiedData;
    }

# IDataPersistence

An interface which is inherited by objects that need to be saved and loaded

    public interface IDataPersistence
    {
    void LoadData(GameData data);
    void SaveData(ref GameData data);
    }

# Save Slots Menu

Displays the save slots

    public class SaveSlotsMenu : MonoBehaviour
    {
    private SaveSlot[] saveSlots;

    public bool isLoadingGame = false;

    public void Awake()
    {
        saveSlots = this.GetComponentsInChildren<SaveSlot>();
    } 

When clicked it either creates a new game or loads the found position

    public void OnSaveSlotClicked(SaveSlot slot)
    {
        DataPersistenceManager.instance.ChangeSelectedProfileId(slot.GetProfileID());
        if(!isLoadingGame)
        {
            DataPersistenceManager.instance.NewGame();
        }else
        {
            DataPersistenceManager.instance.LoadGame();
        }
    }

Gathers the data per slot when enabled

     public void ActivateMenu(bool isLoadingGame)
    {
        Dictionary<string, GameData> profilesGameData = DataPersistenceManager.instance.GetAllProfilesGameData();

        this.isLoadingGame = isLoadingGame;

        foreach(SaveSlot saveSlot in saveSlots)
        {
            GameData profileData = null;
            profilesGameData.TryGetValue(saveSlot.GetProfileID(), out profileData);
            saveSlot.SetData(profileData);
            if(profileData == null && isLoadingGame)
            {
                saveSlot.SetButton(false);
            }else
            {
                saveSlot.SetButton(true);
            }
        }
    }

# SerializableDictionary

Dictionaries can't be converted to a json, so I made my own dictionary. Suck it Microsoft.

    [System.Serializable]
    public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, ISerializationCallbackReceiver
    {
    [SerializeField] private List<TKey> keys = new List<TKey>();
    [SerializeField] private List<TValue> values = new List<TValue>();
    public void OnBeforeSerialize()
    {
        keys.Clear();
        values.Clear();
        foreach(KeyValuePair<TKey, TValue> pair in this)
        {
            keys.Add(pair.Key);
            values.Add(pair.Value);
        }
    }

    public void OnAfterDeserialize() 
    {
        this.Clear();

        if(keys.Count != values.Count)
        {
            Debug.LogError("Tried to deserialize a SerializableDictionary, but the amount of keys(" + keys.Count + ") does not match the number of values (" + values.Count + ") which indicates that something went wrong");
        }

        for(int i = 0; i < keys.Count; i++)
        {
            this.Add(keys[i], values[i]);
        }
    }

# Game Data
### !Not up To Date!
This file frequently changes as new items are added but this is all of the data types that are save and converted to a json. It sets each data to the base value and then the loading system can either do nothing or load the data.

    [System.Serializable]
    public class GameData
    {
    public long lastUpdated;

    public List<string> items;

    public string lastScene;

    public Vector3 playerPosition;

    public string selectedQuest;

    public SerializableDictionary<string, bool> itemsCollected;

    public SerializableDictionary<string, float> EnemiesHealth;
    public SerializableDictionary<string, Vector3> EnemiesPos;

    public SerializableDictionary<string, Vector3> NPCPos;
    public SerializableDictionary<string, int> NPCStep;

    public SerializableDictionary<string, SerializableDictionary<Item, int>> ShopKeepers;

    public string primaryWeapon;
    public string secondaryWeapon;
    public string ammo;
    public string consumable;

    public float health;
    public float maxHealth;

    public SerializableDictionary<string, string> questData;

    // the values definied in this constructor will be the default values the game starts with when there's no data to load
    public GameData()
    {
        items = new List<string>();
        lastScene = "Opening";
        playerPosition = Vector3.zero;
        itemsCollected = new SerializableDictionary<string, bool>();
        EnemiesHealth = new SerializableDictionary<string, float>();
        EnemiesPos = new SerializableDictionary<string, Vector3>();
        NPCPos = new SerializableDictionary<string, Vector3>();
        NPCStep = new SerializableDictionary<string, int>();
        ShopKeepers = new SerializableDictionary<string, SerializableDictionary<Item, int>>();
        primaryWeapon = string.Empty;
        secondaryWeapon = string.Empty;
        ammo = string.Empty;
        health = 100;
        maxHealth = 100;
    }