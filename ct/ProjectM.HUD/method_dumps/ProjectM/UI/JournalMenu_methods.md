Type: JournalMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenu
	System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> get_AchievementSubTasksInProgress()
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> _AchievementSubTasksInProgress = this._AchievementSubTasksInProgress
		return _AchievementSubTasksInProgress



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenu
	StunShared.UI.UI_Cache`1<ProjectM.UI.JournalCategoryEntry> get_CatecgoryCache()
		StunShared.UI.UI_Cache`1<ProjectM.UI.JournalCategoryEntry> _CategoryCache = this._CategoryCache
		return _CategoryCache



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenu
	StunShared.UI.UI_Cache`1<ProjectM.UI.AchievementEntry> get_AchievementCache()
		StunShared.UI.UI_Cache`1<ProjectM.UI.AchievementEntry> _AchievementCache = this._AchievementCache
		return _AchievementCache



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenu
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenu
	System.Void Awake()

		if (this._Initialized == False)
		    StunShared.UI.UI_Cache`1<ProjectM.UI.JournalCategoryEntry> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.JournalCategoryEntry>()

		    uI_Cache..ctor()
		    this._CategoryCache = uI_Cache
		    StunShared.UI.UI_Cache`1<ProjectM.UI.AchievementEntry> uI_Cache2 = new StunShared.UI.UI_Cache`1<ProjectM.UI.AchievementEntry>()

		    uI_Cache2..ctor()
		    this._AchievementCache = uI_Cache2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenu
	System.Void Initialize()

		if (this._Initialized == False)
		    StunShared.UI.UI_Cache`1<ProjectM.UI.JournalCategoryEntry> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.JournalCategoryEntry>()

		    uI_Cache..ctor()
		    this._CategoryCache = uI_Cache
		    StunShared.UI.UI_Cache`1<ProjectM.UI.AchievementEntry> uI_Cache2 = new StunShared.UI.UI_Cache`1<ProjectM.UI.AchievementEntry>()

		    uI_Cache2..ctor()
		    this._AchievementCache = uI_Cache2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenu
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> list = new System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>()

		list..ctor()
		this._AchievementSubTasksInProgress = list

		base..ctor()
		return


