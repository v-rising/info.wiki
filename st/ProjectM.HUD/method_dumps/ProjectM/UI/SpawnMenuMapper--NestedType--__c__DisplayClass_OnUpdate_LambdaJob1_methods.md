Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.SpawnMenu menu)
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.UI.HUDElementType hideHUDElements = menu.HideHUDElements

		ProjectM.UI.HUDElementController.HideElement(hideHUDElements) //(HUDElementType elementType)
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local7 = 0

		if ( <= local7)
		    ulong local8 = 0

		    ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		    inputSystem.GetKeyInputMap()
		    StunShared.UI.Motion2DInOut motion = menu.Motion
		    System.Boolean localIsSleeping = this.localIsSleeping

		    StunShared.UI.Evaluateable/State state = motion.Evaluate(localIsSleeping) //(Boolean show)

		    if (this.localIsSleeping == local4)
		        System.Boolean local16 = state == 2
		    endif
            

		    if (local4 == 0)
                goto INSN_180673658
            endif
		    . = 1

		    INSN_180673658:
		     += 48

		    System.Boolean boolean = .UpdateValue<System.String>(local4) //(T newValue)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean2 = .Set()
		    LocalizedText spawnText = menu.SpawnText

		    spawnText.Set(local3) //(LocalizedString localizedString)
		    LocalizedText spawnText2 = menu.SpawnText

		    UnityEngine.GameObject gameObject = spawnText2.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		    ulong local27 = 0

		    System.Boolean hideWakeupMenu = ProjectM.UI.DisableUISettings.GetHideWakeupMenu()
		    LocalizedText spawnText3 = menu.SpawnText

		    UnityEngine.GameObject gameObject2 = spawnText3.gameObject
		    System.Boolean local32 = hideWakeupMenu == False

		    StunShared.UI.UIHelper.SetActive(gameObject2, local32) //(GameObject gameObject, Boolean isActive)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.SpawnMenuMapper/<>c__DisplayClass15_0& displayClass)
		this.<>4__this = constant1
		System.Boolean localIsSleeping = displayClass.localIsSleeping
		this.localIsSleeping = localIsSleeping
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.SpawnMenuMapper/<>c__DisplayClass15_0& displayClass)
		displayClass.<>4__this = constant1
		System.Boolean localIsSleeping = this.localIsSleeping
		displayClass.localIsSleeping = localIsSleeping
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.SpawnMenu spawnMenu = .For(entity) //(Entity entity)

		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob1.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.SpawnMenuMapper componentSystem, ProjectM.UI.SpawnMenuMapper/<>c__DisplayClass15_0& displayClass)
		this.<>4__this = constant1
		System.Boolean localIsSleeping = displayClass.localIsSleeping
		this.localIsSleeping = localIsSleeping
		return


