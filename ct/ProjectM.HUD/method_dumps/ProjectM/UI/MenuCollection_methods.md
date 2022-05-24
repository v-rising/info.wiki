Type: MenuCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuCollection
	System.Void Awake()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.UI.MenuButtonData> menuButtons = this.MenuButtons

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == 0)
		          = local1.

		        System.Boolean boolean2 = this.RequirementMet()

		        if (boolean2 != False)
		            UnityEngine.RectTransform buttonsParent = this.ButtonsParent
		            ProjectM.UI.MenuButton menuButtonPrefab = this.MenuButtonPrefab

		            ProjectM.UI.MenuButton menuButton = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.MenuButton>(menuButtonPrefab, buttonsParent) //(T prefab, RectTransform anchor)

		            menuButton.Initialize(local1) //(MenuButtonData menuButton)
		            System.Collections.Generic.List`1<ProjectM.UI.MenuButton> _InstancedButtons = this._InstancedButtons

		            _InstancedButtons.Add(menuButton) //(T item)
		        endif
                

		        .Dispose()

		        if (local14 != 0)
                    goto INSN_181E0174F
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_181E0174F:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuCollection
	System.Boolean RequirementMet(ProjectM.UI.MenuEntryRequirement requirement)
		System.Int32 local2 = requirement.value__
		ulong local3 = 0

		if (local2 != 0)

		    if (local2 != 0)

		        if (local2 == 1)
		            ulong local4 = 0

		            Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		            ProjectM.Auth.SteamPlatformSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		            System.Boolean boolean = existingSystem.TryGetPlatformId(local3) //(UInt64& platformId)

		            if (boolean != False)

		                System.Boolean boolean2 = ProjectM.Shared.ServerHistory.TryGetServerHistory(local3, local3) //(UInt64 platformId, ServerHistory& serverHistory)
		                  = local3.
		            endif
                    
		            ProjectM.ServerHostSettings serverHostSettings = new ProjectM.ServerHostSettings()

		            serverHostSettings..ctor()
		            ulong local14 = 0
		            System.String localPath = ProjectM.ServerHostSettings.LocalPath

		            serverHostSettings.LoadFromFile(localPath, local14) //(String filePath, Boolean logIfFileDoesntExist)
		            ulong local16 = 0

		            System.Collections.Generic.List`1<ProjectM.SaveFileData> serversWithSaves = ProjectM.ServerRuntimeSettings.GetServersWithSaves()
		            System.Boolean local18 =  > 0
		            return local18
		        endif
                
		        ulong local19 = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		        ProjectM.GeneralSettings general = clientSettings.General
		        System.String serverPath = general.ServerPath
		        ulong local23 = 0

		        [instruction error - managed method being called is null]

		        if (clientSettings != 0)
                    goto INSN_181E0196C
                endif

		        System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(serverPath) //(String value)

		        if (isNullOrWhiteSpace == False)
                    goto INSN_181E01934
                endif
		        ulong local26 = 0
		        return local26

		        INSN_181E01934:

		        System.String fullPath = System.IO.Path.GetFullPath(serverPath) //(String path)

		        System.Boolean boolean3 = System.IO.File.Exists(fullPath) //(String path)
		        return boolean3
		    endif
            
		endif
        
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuCollection
	System.Void SelectFirst()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MenuCollection
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.MenuButtonData> list = new System.Collections.Generic.List`1<ProjectM.UI.MenuButtonData>()

		list..ctor()
		this.MenuButtons = list
		System.Collections.Generic.List`1<ProjectM.UI.MenuButton> list2 = new System.Collections.Generic.List`1<ProjectM.UI.MenuButton>()

		list2..ctor()
		this._InstancedButtons = list2

		base..ctor()
		return


