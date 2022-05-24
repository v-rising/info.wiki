Type: <>c__DisplayClass_ConsumeItemOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = .HasComponent<ProjectM.ConsumeItemOnGameplayEvent>(spellSource) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer = .GetBuffer<ProjectM.GameplayEventIdMapping>(local8) //(Entity entity)
		    ulong local12 = 0

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.ConsumeItemOnGameplayEvent> buffer2 = .GetBuffer<ProjectM.ConsumeItemOnGameplayEvent>(local12) //(Entity entity)
		    ulong local16 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item

		        T item2 = .Item

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            T item3 = .Item

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)

		                T item4 = .Item

		                ProjectM.GameplayEventIdMapping.MarkUsed()

		                T item5 = .Item

		                if (item5 == 1)
		                endif
                        
		                ulong local32 = 0

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                T item6 = .Item

		                T item7 = .Item

		                System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()
		                ulong local38 = 0

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer3 = .GetBuffer<ProjectM.GameplayEventIdMapping>(local38) //(Entity entity)
		                ulong local42 = 0

		                Unity.Entities.EntityManager entityManager6 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.ConsumeItemOnGameplayEvent> buffer4 = .GetBuffer<ProjectM.ConsumeItemOnGameplayEvent>(local42) //(Entity entity)
		            endif
                    
		            local16 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		displayClass.<>4__this = constant1
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .
		  = .
		  = .

		ProjectM.EntityOwner entityOwner = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent <>c__DisplayClass_ConsumeItemOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_ConsumeItemOnGameplayEvent.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.GameplayEvent> runtime_gameplayEvent = runtimes.runtime_gameplayEvent
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.EntityOwner> runtime_entityOwner = runtimes.runtime_entityOwner
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime


