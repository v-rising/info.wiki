Type: <>c__DisplayClass_ChangeBloodOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent
	System.Void OriginalLambdaBody(ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 88 = 88
		System.Int32 88 = 88
		ulong local7 = 0
		System.Int32 88 = 88
		System.Int32 88 = 88
		System.Int32 88 = 88
		System.Int32 88 = 88

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.Boolean boolean = .HasComponent<ProjectM.ChangeBloodOnGameplayEvent>(spellSource) //(Entity entity)

		if (boolean != False)
		    ulong local17 = 0

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.ChangeBloodOnGameplayEvent> buffer = .GetBuffer<ProjectM.ChangeBloodOnGameplayEvent>(local17) //(Entity entity)

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local23 = 0
		        ulong local24 = 0

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer2 = .GetBuffer<ProjectM.GameplayEventIdMapping>(local24) //(Entity entity)

		        T item = .Item
		          = .

		        T item2 = .Item
		          = .

		        System.Boolean boolean2 = ProjectM.GameplayEventIdMapping.Check()

		        if (boolean2 != False)
		            ulong local33 = 0
		            Unity.Entities.Entity spellTarget = gameplayEvent.SpellTarget
		            Unity.Entities.Entity target = gameplayEvent.Target

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
		            else
		                Unity.Entities.Entity target2 = gameplayEvent.Target
		            endif
                    

		            T item3 = spellTarget.Item

		            if ( == local4)
                        goto INSN_180A92FA3
                    endif

		            T item4 = spellTarget.Item

		            if ( == 1)
                        goto INSN_180A92E7E
                    endif

		            T item5 = spellTarget.Item

		            if ( == 2)
                        goto INSN_180A92D4F
                    endif

		            T item6 = spellTarget.Item

		            if ( == 3)
                        goto INSN_180A92B24
                    endif

		            T item7 = spellTarget.Item

		            if ( == 4)
                        goto INSN_180A929E1
                    endif

		            T item8 = spellTarget.Item

		            if ( == 5)
                        goto INSN_180A9296A
                    endif

		            T item9 = spellTarget.Item

		            if ( != 6)
                        goto INSN_180A930EE
                    endif
		            EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer

		            T item10 = spellTarget.Item
		            ulong local55 = 0
		              = .

		            [instruction error - managed method being called is null]

		            INSN_180A9296A:

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodConsumeSource>()

		            if (boolean3 == False)
                        goto INSN_180A930EE
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local59 = 0

		            entityManager4.AddConsumedEvent()

		            INSN_180A929E1:

		            Unity.Entities.EntityManager entityManager5 = .EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.BloodConsumeSource>(entityManager5, target, local59) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean4 == False)
                        goto INSN_180A930F5
                    endif
		            EntityCommandBufferSafe healthCommandBuffer2 = this.healthCommandBuffer
		            ulong local64 = 0

		            [instruction error - managed method being called is null]

		            Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()

		            Unity.Entities.EntityManager entityManager6 = .EntityManager

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()
		            ulong local69 = 0

		            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		            [instruction error - managed method being called is null]

		            INSN_180A92B24:

		            T item11 = .Item
		              = .

		            T item12 = .Item
		            ulong local73 = 0

		            Unity.Entities.EntityManager entityManager7 = .EntityManager

		            System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.StoredBlood>(entityManager7, local73, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean6 == False)
                        goto INSN_180A92BB3
                    endif

		            INSN_180A92BB3:
		            ulong local76 = 0

		            Unity.Entities.EntityManager entityManager8 = .EntityManager

		            System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityOwner>(entityManager8, local76, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean7 == False)
                        goto INSN_180A92C27
                    endif
		            ulong local79 = 0

		            Unity.Entities.EntityManager entityManager9 = .EntityManager

		            System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.StoredBloodAbility>(entityManager9, local79, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean8 == False)
                        goto INSN_180A92C27
                    endif

		            INSN_180A92C27:
		            EntityCommandBufferSafe healthCommandBuffer3 = this.healthCommandBuffer

		            T item13 = entityManager9.Item
		            ulong local84 = 0
		              = .

		            [instruction error - managed method being called is null]

		            Unity.Entities.Entity entity2 = ProjectM.StatChangeEvent.CreateStatChangeEvent()

		            Unity.Entities.EntityManager entityManager10 = .EntityManager

		            System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()
		            ulong local89 = 0

		            .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		            [instruction error - managed method being called is null]

		            INSN_180A92D4F:
		            Unity.Entities.EntityManager entityManager11 = this.entityManager

		            System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>(entityManager11, target2, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean10 == False)
                        goto INSN_180A930EE
                    endif
		            Unity.Entities.EntityManager entityManager12 = this.entityManager

		            System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>(entityManager12, entity2, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean11 == False)
                        goto INSN_180A930EE
                    endif

		            if (local89 > local23)
                        goto INSN_180A92DC8
                    endif

		            INSN_180A92DC8:
		            EntityCommandBufferSafe healthCommandBuffer4 = this.healthCommandBuffer
		            ulong local96 = 0

		            [instruction error - managed method being called is null]

		            Unity.Entities.Entity entity3 = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		            ulong local98 = 0
		            ulong local99 = 0

		            [instruction error - managed method being called is null]

		            .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		            [instruction error - managed method being called is null]

		            INSN_180A92E7E:
		            Unity.Entities.EntityManager entityManager13 = this.entityManager

		            System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		            if (boolean12 == False)
                        goto INSN_180A930EE
                    endif
		            Unity.Entities.EntityManager entityManager14 = this.entityManager

		            System.Boolean boolean13 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		            if (boolean13 == False)
                        goto INSN_180A930EE
                    endif
		            ulong local106 = 0
		            EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer

		            [instruction error - managed method being called is null]

		            Unity.Entities.Entity entity4 = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		            ulong local110 = 0
		            ulong local111 = 0

		            [instruction error - managed method being called is null]

		            .AssertEntitySpawnedWithinECB(entity4) //(Entity entity)

		            [instruction error - managed method being called is null]
		            ulong local115 = 0

		            [instruction error - managed method being called is null]

		            INSN_180A92FA3:
		            Unity.Entities.EntityManager entityManager15 = this.entityManager

		            System.Boolean boolean14 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		            if (boolean14 == False)
                        goto INSN_180A930EE
                    endif
		            Unity.Entities.EntityManager entityManager16 = this.entityManager

		            System.Boolean boolean15 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		            if (boolean15 == False)
                        goto INSN_180A930EE
                    endif
		            ulong local120 = 0
		            EntityCommandBufferSafe spawnCommandBuffer2 = this.spawnCommandBuffer

		            [instruction error - managed method being called is null]

		            Unity.Entities.Entity entity5 = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		            ulong local124 = 0
		            ulong local125 = 0

		            [instruction error - managed method being called is null]

		            .AssertEntitySpawnedWithinECB(entity5) //(Entity entity)

		            [instruction error - managed method being called is null]
		            EntityCommandBufferSafe spawnCommandBuffer3 = this.spawnCommandBuffer
		            ulong local129 = 0

		            [instruction error - managed method being called is null]

		            Unity.Entities.Entity entity6 = ProjectM.StatChangeEvent.CreateStatChangeEvent()

		            INSN_180A930EE:

		            INSN_180A930F5:
		        endif
                
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		this.healthCommandBuffer = healthCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		displayClass.<>4__this = constant1
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		displayClass.healthCommandBuffer = healthCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .
		  = .
		  = .

		ProjectM.EntityOwner entityOwner = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent <>c__DisplayClass_ChangeBloodOnGameplayEvent = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_ChangeBloodOnGameplayEvent.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.GameplayEvent> runtime_gameplayEvent = runtimes.runtime_gameplayEvent
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.EntityOwner> runtime_entityOwner = runtimes.runtime_entityOwner
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		this.<>4__this = constant1
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		this.healthCommandBuffer = healthCommandBuffer
		return


