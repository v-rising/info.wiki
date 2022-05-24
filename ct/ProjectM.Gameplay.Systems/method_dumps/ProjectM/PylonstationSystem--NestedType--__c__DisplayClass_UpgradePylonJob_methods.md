Type: <>c__DisplayClass_UpgradePylonJob


	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.UpgradePylonEvent& upgradeEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.PylonstationSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.Pylonstation>(local5) //(Entity entity)

		    if (boolean2 != False)
		        ProjectM.PylonstationSystem <>4__this2 = this.<>4__this
		        Unity.Entities.Entity character = fromCharacter.Character

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local5, entityManager2) //(Entity interactor, Entity inventory, EntityManager entityManager)

		        if (isInteractingWithInventory != False)
		            ProjectM.PylonstationSystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            ProjectM.Pylonstation componentData = <>4__this3.GetComponentData<ProjectM.Pylonstation>()
		            ProjectM.PylonstationSystem <>4__this4 = this.<>4__this
		              = componentData.

		            Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationUpgradesBuffer> buffer = .GetBuffer<ProjectM.PylonstationUpgradesBuffer>()

		            System.Int32 length = .Length

		            if (length > 0)

		                ProjectM.PylonstationUpgradesBuffer item = .Item
		                ProjectM.PylonstationSystem <>4__this5 = this.<>4__this
		                ProjectM.GameDataSystem _GameDataSystem = <>4__this5._GameDataSystem
		                ProjectM.PrefabGUID local35 = item.UpgradeGuid

		                System.Boolean boolean3 = <>4__this5.TryGetValue()

		                if (boolean3 != False)

		                    if (<>4__this5 == boolean3)
                                goto INSN_181BC5461
                            endif
		                endif
                        
		                local5 += 1

		                System.Int32 length2 = <>4__this5.Length
		            endif
                    
		        endif
                
		        return

		        INSN_181BC5461:
		        ProjectM.PylonstationSystem <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this6.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.UpgradeRequirementBuffer> buffer2 = .GetBuffer<ProjectM.UpgradeRequirementBuffer>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		        if (nativeArray <= 0)
                    goto INSN_181BC5590
                endif
		        ProjectM.PylonstationSystem <>4__this7 = this.<>4__this
		        ProjectM.GameDataSystem _GameDataSystem2 = <>4__this7._GameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem2.ManagedDataRegistry

		        System.Boolean boolean4 = _GameDataSystem2.TryGet<ProjectM.ManagedItemData>()

		        if (boolean4 == False)
                    goto INSN_181BC5561
                endif
		        ProjectM.PylonstationSystem <>4__this8 = this.<>4__this
		        ulong local51 = 0

		        Unity.Entities.EntityManager entityManager6 = <>4__this8.EntityManager

		        System.Boolean boolean5 = ProjectM.InventoryUtilities.HasItemInInventory()

		        if (boolean5 == False)
                    goto INSN_181BC5579
                endif

		        INSN_181BC5561:
		        local5 += 1

		        INSN_181BC5579:

		        if (this.buildCostsDisabled == local5)
                    goto INSN_181BC540F
                endif

		        INSN_181BC5590:

		        if (this.buildCostsDisabled != local5)
                    goto INSN_181BC59D3
                endif

		        if (boolean5 <= False)
                    goto INSN_181BC55FB
                endif
		        ProjectM.PylonstationSystem <>4__this9 = this.<>4__this

		        Unity.Entities.EntityManager entityManager7 = <>4__this9.EntityManager

		        ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()
		        local5 += 1

		        INSN_181BC55FB:
		        ProjectM.PylonstationSystem <>4__this10 = this.<>4__this
		         += 1

		        Unity.Entities.EntityManager entityManager8 = <>4__this10.EntityManager

		        .SetComponentData<ProjectM.Pylonstation>()
		        ProjectM.PylonstationSystem <>4__this11 = this.<>4__this

		        Unity.Entities.EntityManager entityManager9 = <>4__this11.EntityManager
		        ProjectM.PylonstationSystem <>4__this12 = this.<>4__this
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this12._PrefabCollectionSystem

		        Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem.NetworkedSequencePrefab

		        Unity.Entities.Entity entity = .Instantiate(networkedSequencePrefab) //(Entity srcEntity)
		        ProjectM.PylonstationSystem <>4__this13 = this.<>4__this

		        Unity.Entities.EntityManager entityManager10 = <>4__this13.EntityManager
		        ulong local72 = 0
		        ulong local73 = 0

		        [instruction error - managed method being called is null]
		          = local72.

		        .SetComponentData<ProjectM.Sequencer.SpawnSequenceForEntity>(entity, local73) //(Entity entity, T componentData)
		        ProjectM.PylonstationSystem <>4__this14 = this.<>4__this

		        Unity.Entities.EntityManager entityManager11 = <>4__this14.EntityManager
		        ProjectM.PylonstationSystem <>4__this15 = this.<>4__this

		        Unity.Entities.EntityManager entityManager12 = <>4__this15.EntityManager

		        Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData2.

		        .SetComponentData<Unity.Transforms.Translation>(entity, local5) //(Entity entity, T componentData)
		        ProjectM.PylonstationSystem <>4__this16 = this.<>4__this

		        Unity.Entities.EntityManager entityManager13 = <>4__this16.EntityManager
		        ProjectM.PylonstationSystem <>4__this17 = this.<>4__this

		        Unity.Entities.EntityManager entityManager14 = <>4__this17.EntityManager

		        Unity.Transforms.Rotation componentData3 = .GetComponentData<Unity.Transforms.Rotation>()

		        .SetComponentData<Unity.Transforms.Rotation>()

		        if (entity <= 0)
                    goto INSN_181BC540F
                endif
		        ProjectM.PylonstationSystem <>4__this18 = this.<>4__this

		        Unity.Entities.EntityManager entityManager15 = <>4__this18.EntityManager

		        System.Boolean boolean6 = .HasComponent<ProjectM.InventoryBuffer>(local5) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_181BC59C2
                endif
		        ProjectM.PylonstationSystem <>4__this19 = this.<>4__this

		        Unity.Entities.EntityManager entityManager16 = <>4__this19.EntityManager

		        System.Boolean boolean7 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(local5) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_181BC59C2
                endif
		        ProjectM.PylonstationSystem <>4__this20 = this.<>4__this

		        Unity.Entities.EntityManager entityManager17 = <>4__this20.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer3 = <>4__this20.GetBuffer<ProjectM.InventoryBuffer>()

		        System.Int32 int32 = <>4__this20.Add()
		        ProjectM.PylonstationSystem <>4__this21 = this.<>4__this

		        Unity.Entities.EntityManager entityManager18 = <>4__this21.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer4 = <>4__this21.GetBuffer<ProjectM.Restricted_InventoryBuffer>()

		        T item2 = <>4__this21.Item

		        System.Int32 int322 = <>4__this21.Add()

		        INSN_181BC59C2:
		        local5 += 1

		        INSN_181BC59D3:
		        ProjectM.PylonstationSystem <>4__this22 = this.<>4__this
		         += 1

		        Unity.Entities.EntityManager entityManager19 = <>4__this22.EntityManager

		        .SetComponentData<ProjectM.Pylonstation>()

		        if (entity <= 0)
                    goto INSN_181BC5BAE
                endif
		        ProjectM.PylonstationSystem <>4__this23 = this.<>4__this

		        Unity.Entities.EntityManager entityManager20 = <>4__this23.EntityManager

		        System.Boolean boolean8 = .HasComponent<ProjectM.InventoryBuffer>(local5) //(Entity entity)

		        if (boolean8 == False)
                    goto INSN_181BC5BA2
                endif
		        ProjectM.PylonstationSystem <>4__this24 = this.<>4__this

		        Unity.Entities.EntityManager entityManager21 = <>4__this24.EntityManager

		        System.Boolean boolean9 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(local5) //(Entity entity)

		        if (boolean9 == False)
                    goto INSN_181BC5BA2
                endif
		        ProjectM.PylonstationSystem <>4__this25 = this.<>4__this

		        Unity.Entities.EntityManager entityManager22 = <>4__this25.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer5 = <>4__this25.GetBuffer<ProjectM.InventoryBuffer>()

		        System.Int32 int323 = <>4__this25.Add()
		        ProjectM.PylonstationSystem <>4__this26 = this.<>4__this

		        Unity.Entities.EntityManager entityManager23 = <>4__this26.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer6 = <>4__this26.GetBuffer<ProjectM.Restricted_InventoryBuffer>()

		        T item3 = <>4__this26.Item

		        System.Int32 int324 = <>4__this26.Add()

		        INSN_181BC5BA2:
		        local5 += 1

		        INSN_181BC5BAE:
		        ProjectM.PylonstationSystem <>4__this27 = this.<>4__this

		        Unity.Entities.EntityManager entityManager24 = <>4__this27.EntityManager
		        ProjectM.PylonstationSystem <>4__this28 = this.<>4__this
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = <>4__this28._PrefabCollectionSystem

		        Unity.Entities.Entity networkedSequencePrefab2 = _PrefabCollectionSystem2.NetworkedSequencePrefab

		        Unity.Entities.Entity entity2 = .Instantiate(networkedSequencePrefab2) //(Entity srcEntity)
		        ProjectM.PylonstationSystem <>4__this29 = this.<>4__this

		        Unity.Entities.EntityManager entityManager25 = <>4__this29.EntityManager
		        ulong local150 = 0
		        ulong local151 = 0

		        [instruction error - managed method being called is null]
		          = local150.

		        .SetComponentData<ProjectM.Sequencer.SpawnSequenceForEntity>(entity2, local151) //(Entity entity, T componentData)
		        ProjectM.PylonstationSystem <>4__this30 = this.<>4__this

		        Unity.Entities.EntityManager entityManager26 = <>4__this30.EntityManager
		        ProjectM.PylonstationSystem <>4__this31 = this.<>4__this

		        Unity.Entities.EntityManager entityManager27 = <>4__this31.EntityManager

		        Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData4.

		        .SetComponentData<Unity.Transforms.Translation>(entity2, local5) //(Entity entity, T componentData)
		        ProjectM.PylonstationSystem <>4__this32 = this.<>4__this

		        Unity.Entities.EntityManager entityManager28 = <>4__this32.EntityManager
		        ProjectM.PylonstationSystem <>4__this33 = this.<>4__this

		        Unity.Entities.EntityManager entityManager29 = <>4__this33.EntityManager

		        Unity.Transforms.Rotation componentData5 = <>4__this33.GetComponentData<Unity.Transforms.Rotation>()

		        .SetComponentData<Unity.Transforms.Rotation>()
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob
	System.Void ReadFromDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.PylonstationSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob
	System.Void WriteToDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.PylonstationSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Boolean buildCostsDisabled = this.buildCostsDisabled
		displayClass.buildCostsDisabled = buildCostsDisabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.UpgradePylonEvent upgradePylonEvent = .For()

		T t = .For()

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob <>c__DisplayClass_UpgradePylonJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_UpgradePylonJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_upgradeEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpgradePylonJob
	System.Void ScheduleTimeInitialize(ProjectM.PylonstationSystem componentSystem, ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.PylonstationSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		return


