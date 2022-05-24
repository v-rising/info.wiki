Type: InitializeUI


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InitializeUI
	static System.Void ResetAlreadyShown()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InitializeUI
	static StunLocalization.LocalizationSettings get_LocalizationSettings()
		ProjectM.UI.InitializeUI/<>c__DisplayClass5_0 enumeratorInstance = new ProjectM.UI.InitializeUI/<>c__DisplayClass5_0()

		enumeratorInstance..ctor()
		System.Collections.Generic.List`1<StunLocalization.LocalizationCode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationCode>()

		list..ctor()
		enumeratorInstance.localizationCodes = list
		System.Collections.Generic.List`1<StunLocalization.LocalizationCode> localizationCodes = enumeratorInstance.localizationCodes
		StunLocalization.LocalizationCode localizationCode = new StunLocalization.LocalizationCode()
		ulong local6 = 0

		localizationCode..ctor("\n", "
        ", "") //(String key, String value, String description)

		localizationCodes.Add(localizationCode) //(T item)
		ulong local7 = 0
		ulong local8 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String string = System.IO.Path.Combine(streamingAssetsPath, "Localization") //(String path1, String path2)
		System.Action`1<System.String> <>9__5_0 = ProjectM.UI.InitializeUI/<>c.<>9__5_0

		if (<>9__5_0 == 0)
		    ProjectM.UI.InitializeUI/<>c <>c = ProjectM.UI.InitializeUI/<>c.<>9
		    System.Action`1<System.String> action = new System.Action`1<System.String>()

		    action..ctor(<>c, {'<get_LocalizationSettings>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.InitializeUI/<>c.<>9 = action
		endif
        
		System.Action`1<System.String> <>9__5_1 = ProjectM.UI.InitializeUI/<>c.<>9__5_1

		if (<>9__5_1 != 0)
            goto INSN_18127265A
        endif
		ProjectM.UI.InitializeUI/<>c <>c2 = ProjectM.UI.InitializeUI/<>c.<>9
		System.Action`1<System.String> action2 = new System.Action`1<System.String>()

		action2..ctor(<>c2, {'<get_LocalizationSettings>b__5_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.UI.InitializeUI/<>c.<>9 = action2

		INSN_18127265A:
		System.Action`1<System.String> <>9__5_2 = ProjectM.UI.InitializeUI/<>c.<>9__5_2

		if (<>9__5_2 != 0)
            goto INSN_18127270C
        endif
		ProjectM.UI.InitializeUI/<>c <>c3 = ProjectM.UI.InitializeUI/<>c.<>9
		System.Action`1<System.String> action3 = new System.Action`1<System.String>()

		action3..ctor(<>c3, {'<get_LocalizationSettings>b__5_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.UI.InitializeUI/<>c.<>9 = action3

		INSN_18127270C:
		System.Func`1<System.Collections.Generic.List`1<StunLocalization.LocalizationCode>> func = new System.Func`1<System.Collections.Generic.List`1<StunLocalization.LocalizationCode>>()

		func..ctor(enumeratorInstance, {'<get_LocalizationSettings>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		il2cppMethodInfo. = local7
		il2cppMethodInfo. = 
		il2cppMethodInfo. = local7
		return il2cppMethodInfo
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InitializeUI
	System.Void Awake()
		ulong local2 = 0
		ulong local3 = 0

		StunLocalization.LocalizationSettings localizationSettings = ProjectM.UI.InitializeUI.LocalizationSettings
		System.Action`1<System.String> onLog = localizationSettings.OnLog
		System.String defaultLanguage = localizationSettings.DefaultLanguage

		StunLocalization.Localization.Initialize()
		ulong local10 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.InterfaceSettings interface = clientSettings.Interface
		System.String language = interface.Language

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(language) //(String value)

		if (isNullOrEmpty == False)
		    ulong local16 = 0

		    ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.InterfaceSettings interface2 = clientSettings2.Interface
		    System.String language2 = interface2.Language

		    StunLocalization.Localization.LoadLanguage(language2) //(String language)
		endif
        
		ulong local21 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode != False)
            goto INSN_18127220B
        endif

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		ProjectM.SceneLoadSystem existingSystem = world.GetExistingSystem<ProjectM.SceneLoadSystem>()

		Unity.Scenes.SceneSystemGroup existingSystem2 = world.GetExistingSystem<Unity.Scenes.SceneSystemGroup>()
		ulong local27 = 0

		ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings

		if (gameDataSettings.UseSubscenesForUI != local2)
            goto INSN_181272068
        endif

		Unity.Entities.EntityManager entityManager = world.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)
            goto INSN_18127203F
        endif
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> uIConversionPrefab = this.UIConversionPrefab

		ProjectM.GameDataBootstrap.ConvertWithoutSubScenes(world, uIConversionPrefab) //(World targetWorld, WeakAssetReference`1 conversionPrefab)

		INSN_18127203F:

		.Dispose()

		if (local2 != 0)
            goto INSN_18127222A
        endif

		INSN_181272068:
		Unity.Scenes.SubScene subScene_UI = this.SubScene_UI
		ulong local38 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(subScene_UI, local38) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18127212D
        endif

		UnityEngine.Debug.Log("Load SubScene UI Scene") //(Object message)

		Unity.Entities.Entity entity = existingSystem.LoadSceneAsync()

		existingSystem2.Update()

		INSN_18127212D:
		ulong local44 = 0

		UnityEngine.SceneManagement.Scene activeScene = UnityEngine.SceneManagement.SceneManager.GetActiveScene()

		System.Int32 buildIndex = .buildIndex

		if (buildIndex == 0)
            goto INSN_1812721D6
        endif
		ProjectM.ServerHostSettings serverHostSettings = new ProjectM.ServerHostSettings()

		serverHostSettings..ctor()
		ulong local51 = 0
		System.String localPath = ProjectM.ServerHostSettings.LocalPath

		serverHostSettings.LoadFromFile(localPath, local51) //(String filePath, Boolean logIfFileDoesntExist)

		INSN_1812721D6:

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)

		INSN_18127220B:
		return
		throw new System.NullReferenceException()

		INSN_18127222A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InitializeUI
	System.Void .ctor()

		base..ctor()
		return


