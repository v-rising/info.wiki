Type: MainMenuCanvasBase


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasBase
	System.Void Awake()
		UnityEngine.EventSystems.EventSystem eventSystemPrefab = this.EventSystemPrefab

		StunShared.UI.UIHelper.SpawnEventSystemIfNotExists(eventSystemPrefab) //(EventSystem eventSystemPrefab)

		if (this._StudioManagerSystem == 0)
		    ulong local3 = 0

		    Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		    ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		    this._StudioManagerSystem = orCreateSystem
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasBase
	System.Void Update()

		if (this._StudioManagerSystem == 0)
		    ulong local1 = 0

		    Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		    ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		    this._StudioManagerSystem = orCreateSystem
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasBase
	System.Void TryInitStudioManager()

		if (this._StudioManagerSystem == 0)
		    ulong local1 = 0

		    Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		    ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		    this._StudioManagerSystem = orCreateSystem
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasBase
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasBase
	System.Void OnApplicationFocus(System.Boolean inFocus)
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		ulong local3 = 0

		if (_StudioManagerSystem != 0)
		    Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		    System.Boolean isInitialized = StudioManager.IsInitialized

		    if (isInitialized != False)
		        ProjectM.Audio.StudioManagerSystem _StudioManagerSystem2 = this._StudioManagerSystem
		        Stunlock.Fmod.StudioManager StudioManager2 = _StudioManagerSystem2.<StudioManager>k__BackingField
		        FMOD.Studio.System studioSystem = StudioManager2.studioSystem
		        System.Guid masterBusGuid = ProjectM.Audio.FmodHelper.MasterBusGuid

		        FMOD.RESULT busByID = .getBusByID(masterBusGuid, local3) //(Guid id, Bus& bus)

		        if (busByID == 0)
		            ulong local13 = 0

		            ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		            ProjectM.SoundSettings sound = clientSettings.Sound

		            if (inFocus != False)

		                if (sound.DisableAllSounds == local3)
		                else

		                    if (sound.SoundInBackground == local3)
		                    endif
                            
		                else
		                    System.Boolean local16 = sound.DisableAllSounds != local3
		                endif
                        

		                FMOD.RESULT rESULT = .setMute(local16) //(Boolean mute)
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuCanvasBase
	System.Void .ctor()

		base..ctor()
		return


