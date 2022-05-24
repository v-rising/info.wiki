Type: <>c__DisplayClass_InteractWithPrisonerJon


	Generated Pseudocode:

	Declaring Type: ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.InteractWithPrisonerEvent& interact, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.InteractWithPrisonerSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Prisonstation>(local4) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		        ProjectM.ServerHostData _ServerHostData = serverBootstrapSystem._ServerHostData
		        ProjectM.PrefabGUID prisonerInteractBuff = _ServerHostData.PrisonerInteractBuff

		        System.Boolean boolean3 = .TryGetValue(prisonerInteractBuff, local4) //(TKey key, TValue& item)

		        if (boolean3 != False)
		            ProjectM.InteractWithPrisonerSystem <>4__this2 = this.<>4__this

		            Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		            ProjectM.PrisonCell componentData = .GetComponentData<ProjectM.PrisonCell>()
		            System.Int32 int32 = componentData.LKey_RequiresPhsycicForm._d
		            Unity.Entities.Entity character = fromCharacter.Character
		            ProjectM.EventHelper/PrisonInteraction prisonInteraction = interact.PrisonInteraction

		            if (prisonInteraction == 0)
                        goto INSN_180656737
                    endif

		            if (prisonInteraction == 1)
                        goto INSN_180656737
                    endif

		            if (prisonInteraction == 2)

		                System.Boolean boolean4 = .TryGetSyncedEntity(local4) //(Entity& entity)

		                if (boolean4 != False)
		                    ulong local25 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (boolean4 != False)
		                        ProjectM.InteractWithPrisonerSystem <>4__this3 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		                        ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default
		                        System.Single beast = default.Beast
		                        System.Single reinforcedStructure = default.ReinforcedStructure
		                        System.Single wood = default.Wood
		                        System.Single vBlood = default.VBlood
		                        ulong local40 = 0

		                        Unity.Entities.Entity entity = ProjectM.DealDamageEvent.CreateDealDamageEvent()
		                    endif
                            
		                    return

		                    INSN_180656737:
		                    ulong local47 = 0

		                    if (boolean != True)
                                goto INSN_1806569BE
                            endif
		                    ProjectM.InteractWithPrisonerSystem <>4__this4 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                    System.Boolean boolean5 = EntityManagerExtensions.TryGetBuffer<ProjectM.AttachedBuffer>()

		                    if (boolean5 != False)

		                        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                        System.Boolean boolean6 = .MoveNext()

		                        if (boolean6 == False)
                                    goto INSN_180656866
                                endif

		                        T current = .Current
		                          = .
		                        ProjectM.InteractWithPrisonerSystem <>4__this5 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                        System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		                        if (boolean7 == False)
                                    goto INSN_1806567B0
                                endif

		                        [instruction error - managed method being called is null]

		                        if (boolean7 == False)
                                    goto INSN_1806567B0
                                endif

		                        INSN_180656866:
		                        ulong local63 = 0

		                        .Dispose()

		                        if (local62 != 0)
                                    goto INSN_180656ABB
                                endif

		                        if (local61 != 0)
                                    goto INSN_1806569BE
                                endif

		                        Unity.Entities.EntityManager entityManager6 = .EntityManager

		                        Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		                          = componentData2.

		                        Unity.Entities.EntityManager entityManager7 = .EntityManager
		                        ulong local69 = 0

		                        Unity.Entities.Entity entity2 = ProjectM.ScrollingCombatTextMessage.Create()

		                        INSN_1806569BE:

		                        Unity.Entities.EntityManager entityManager8 = entityManager7.EntityManager

		                        Unity.Entities.Entity entity3 = .Instantiate(local4) //(Entity srcEntity)

		                        Unity.Entities.EntityManager entityManager9 = .EntityManager

		                        .SetComponentData<ProjectM.EntityOwner>()

		                        Unity.Entities.EntityManager entityManager10 = .EntityManager

		                        [instruction error - managed method being called is null]
		                          = entityManager10.

		                        .SetComponentData<ProjectM.EntityCreator>()
		                        throw new System.NullReferenceException()

		                        INSN_180656ABB:



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon
	System.Void ReadFromDisplayClass(ProjectM.InteractWithPrisonerSystem/<>c__DisplayClass5_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.InteractWithPrisonerSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = displayClass.serverBootstrapSystem
		this.serverBootstrapSystem = serverBootstrapSystem
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.Entity sctPrefabEntity = displayClass.sctPrefabEntity
		this.sctPrefabEntity = sctPrefabEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon
	System.Void WriteToDisplayClass(ProjectM.InteractWithPrisonerSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.InteractWithPrisonerSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		displayClass.serverBootstrapSystem = serverBootstrapSystem
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.Entity sctPrefabEntity = this.sctPrefabEntity
		displayClass.sctPrefabEntity = sctPrefabEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon <>c__DisplayClass_InteractWithPrisonerJon = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_InteractWithPrisonerJon.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_interact._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractWithPrisonerSystem/ProjectM.<>c__DisplayClass_InteractWithPrisonerJon
	System.Void ScheduleTimeInitialize(ProjectM.InteractWithPrisonerSystem componentSystem, ProjectM.InteractWithPrisonerSystem/<>c__DisplayClass5_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.InteractWithPrisonerSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = displayClass.serverBootstrapSystem
		this.serverBootstrapSystem = serverBootstrapSystem
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		Unity.Entities.Entity sctPrefabEntity = displayClass.sctPrefabEntity
		this.sctPrefabEntity = sctPrefabEntity
		return


