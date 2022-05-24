Type: <>c__DisplayClass_RunScriptOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = .HasComponent<ProjectM.RunScriptOnGameplayEvent>(spellSource) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.EntityOwner>(entity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        ProjectM.EntityOwner componentData = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)
		    endif
            
		    ulong local16 = 0

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RunScriptOnGameplayEvent> buffer = .GetBuffer<ProjectM.RunScriptOnGameplayEvent>(local16) //(Entity entity)

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()
		    ulong local23 = 0

		    if ( <= 0)
                goto INSN_1821CC966
            endif
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    ulong local26 = 0

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer2 = .GetBuffer<ProjectM.GameplayEventIdMapping>(local26) //(Entity entity)

		    System.Boolean boolean3 = ProjectM.GameplayEventIdMapping.Check()

		    if (boolean3 == False)
                goto INSN_1821CC953
            endif

		    System.Boolean boolean4 = .CheckConditionGroup()

		    if (boolean4 == False)
                goto INSN_1821CC953
            endif
		    ulong local39 = 0

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer3 = .GetBuffer<ProjectM.GameplayEventIdMapping>(local39) //(Entity entity)

		    ProjectM.GameplayEventIdMapping.MarkUsed()

		    .Add()

		    INSN_1821CC953:
		    local23 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.GameplayEventScriptTrigger> gameplayEventScriptTriggers = displayClass.gameplayEventScriptTriggers
		this.gameplayEventScriptTriggers = gameplayEventScriptTriggers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		displayClass.<>4__this = constant1
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.GameplayEventScriptTrigger> gameplayEventScriptTriggers = this.gameplayEventScriptTriggers
		displayClass.gameplayEventScriptTriggers = gameplayEventScriptTriggers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent <>c__DisplayClass_RunScriptOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_RunScriptOnGameplayEvent.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.GameplayEventScriptTrigger> gameplayEventScriptTriggers = displayClass.gameplayEventScriptTriggers
		this.gameplayEventScriptTriggers = gameplayEventScriptTriggers
		return


