Type: <>c__DisplayClass_DropItemOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = .HasComponent<ProjectM.DropItemOnGameplayEvent>(spellSource) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer = .GetBuffer<ProjectM.GameplayEventIdMapping>(local8) //(Entity entity)
		    ulong local12 = 0

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.DropItemOnGameplayEvent> buffer2 = .GetBuffer<ProjectM.DropItemOnGameplayEvent>(local12) //(Entity entity)
		    ulong local16 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		          = .

		        T item2 = .Item
		          = .

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)

		            T item3 = .Item
		              = .

		            System.Boolean boolean3 = .CheckConditionGroup()

		            if (boolean3 != False)

		                T item4 = .Item
		                  = .

		                if (item4 == 1)
		                endif
                        

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                System.Boolean boolean4 = .HasComponent<ProjectM.InventoryOwner>()

		                if (boolean4 == False)
                            goto INSN_180A975E5
                        endif

		                T item5 = .Item
		                  = .

		                ProjectM.GameplayEventIdMapping.MarkUsed()

		                T item6 = .Item
		                  = .

		                if (item6 != 0)
                            goto INSN_180A974CA
                        endif

		                Unity.Entities.EntityManager entityManager5 = .EntityManager
		                Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = this.itemDataLookup

		                T item7 = .Item
		                  = .

		                T item8 = .Item
		                  = .

		                System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryDropItem()

		                INSN_180A974CA:

		                Unity.Entities.EntityManager entityManager6 = entityManager5.EntityManager
		                Unity.Entities.EntityCommandBuffer commandBuffer2 = this.commandBuffer
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup2 = this.itemDataLookup

		                T item9 = .Item
		                Unity.Mathematics.Random random = this.random
		                  = .

		                T item10 = .Item
		                  = .

		                System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.TryDropRandomItem()

		                if (boolean6 == False)
                            goto INSN_180A975E5
                        endif
		                ulong local64 = 0

		                Unity.Entities.EntityManager entityManager7 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer3 = .GetBuffer<ProjectM.GameplayEventIdMapping>(local64) //(Entity entity)
		                ulong local68 = 0

		                Unity.Entities.EntityManager entityManager8 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.DropItemOnGameplayEvent> buffer4 = .GetBuffer<ProjectM.DropItemOnGameplayEvent>(local68) //(Entity entity)
		            endif
                    
		            local16 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = displayClass.itemDataLookup
		this.itemDataLookup = itemDataLookup
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		displayClass.<>4__this = constant1
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = this.itemDataLookup
		displayClass.itemDataLookup = itemDataLookup
		Unity.Mathematics.Random random = this.random
		displayClass.random = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .
		  = .
		  = .

		ProjectM.EntityOwner entityOwner = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent <>c__DisplayClass_DropItemOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_DropItemOnGameplayEvent.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.GameplayEvent> runtime_gameplayEvent = runtimes.runtime_gameplayEvent
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.EntityOwner> runtime_entityOwner = runtimes.runtime_entityOwner
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = displayClass.itemDataLookup
		this.itemDataLookup = itemDataLookup
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		return


