Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EntityOwner& spellOwner, ProjectM.SpellTarget& interactTarget, ProjectM.InteractPickup& interactPickup)
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.InventoryOwner>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Entities.DestroyTag>()

		    if (boolean2 == False)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.Boolean boolean3 = .Exists()

		        if (boolean3 != False)
		            ulong local17 = 0

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.YieldResourcesOnPickup>()

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                System.Boolean boolean5 = .HasComponent<ProjectM.DropTableBuffer>()

		                if (boolean5 != False)

		                    Unity.Entities.EntityManager entityManager6 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>()

		                    System.Int32 length = .Length

		                    if (length > 0)

		                        T item = .Item

		                        if (constant63 == 6)

		                            System.Boolean boolean6 = .TryGetValue()

		                            if (boolean6 != False)
		                                ulong local30 = 0

		                                Unity.Entities.EntityManager entityManager7 = .EntityManager

		                                System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.DropTableData>(entityManager7, local30, local6) //(EntityManager entityManager, Entity entity, T& component)

		                                if (boolean7 != False)
		                                    ulong local33 = 0

		                                    Unity.Entities.EntityManager entityManager8 = .EntityManager

		                                    System.Boolean boolean8 = .HasComponent<ProjectM.DropTableDataBuffer>(local33) //(Entity entity)

		                                    if (boolean8 != False)

		                                        Unity.Entities.EntityManager entityManager9 = .EntityManager

		                                        Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer> buffer2 = .GetBuffer<ProjectM.DropTableDataBuffer>()

		                                        ..ctor()

		                                        Unity.Entities.EntityManager entityManager10 = .EntityManager

		                                        ProjectM.DropUtils.DoDrop()

		                                        System.Int32 length2 = entityManager10.Length

		                                        if (length2 > 0)

		                                            T item2 = entityManager10.Item
		                                              = .

		                                            T item3 = entityManager10.Item

		                                            if (entityManager10 == 0)

		                                                T item4 = entityManager10.Item
		                                                Unity.Mathematics.half materialYieldModifier_Global = this.serverGameSettings.MaterialYieldModifier_Global
		                                                System.UInt16 local50 = materialYieldModifier_Global.value
		                                                System.Int64 local52 = 0x38000000
		                                                local52 += local50
		                                                  =  * .

		                                                Unity.Entities.EntityManager entityManager11 = .EntityManager
		                                                Unity.Entities.EntityDataAccess* local57 = entityManager10.m_EntityDataAccess
		                                                //UNKNOWN CLASS OFFSET READ HERE

		                                                System.Boolean boolean9 = ProjectM.InventoryUtilitiesServer.TryAddOrEquipItem()

		                                                if (boolean9 == False)
                                                            goto INSN_18467FDFF
                                                        endif

		                                                if (constant110 == local6)
                                                            goto INSN_18467FDE0
                                                        endif

		                                                Unity.Entities.EntityManager entityManager12 = .EntityManager

		                                                System.Boolean boolean10 = .HasComponent<Unity.Transforms.Translation>()

		                                                if (boolean10 == False)
                                                            goto INSN_18467FDE0
                                                        endif

		                                                Unity.Entities.EntityManager entityManager13 = .EntityManager

		                                                Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		                                                  = componentData.

		                                                Unity.Entities.EntityManager entityManager14 = .EntityManager
		                                                ProjectM.PrefabGUID resourceGain_Type = this.sctCollection.ResourceGain_Type
		                                                //UNKNOWN CLASS OFFSET READ HERE

		                                                Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()

		                                                ProjectM.SpawnUtility.DisableSpawned()
		                                            else

		                                                if (entityManager10 == 2)

		                                                    if (local6 > 0)

		                                                        System.Boolean boolean11 = .TryGetValue(local6, local6) //(TKey key, TValue& item)

		                                                        if (boolean11 != False)
		                                                            ulong local79 = 0

		                                                            Unity.Entities.EntityManager entityManager15 = .EntityManager

		                                                            Unity.Entities.Entity entity2 = .Instantiate(local79) //(Entity srcEntity)

		                                                            Unity.Entities.EntityManager entityManager16 = .EntityManager
		                                                            ulong local85 = 0

		                                                            Unity.Entities.EntityManager entityManager17 = .EntityManager

		                                                            Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local85) //(Entity entity)
		                                                              = componentData2.

		                                                            .SetComponentData<Unity.Transforms.Translation>()

		                                                            Unity.Entities.EntityManager entityManager18 = .EntityManager
		                                                            ulong local90 = 0

		                                                            Unity.Entities.EntityManager entityManager19 = .EntityManager

		                                                            ProjectM.LastTranslation componentData3 = .GetComponentData<ProjectM.LastTranslation>(local90) //(Entity entity)
		                                                              = componentData3.

		                                                            .SetComponentData<ProjectM.LastTranslation>()

		                                                            Unity.Entities.EntityManager entityManager20 = .EntityManager

		                                                            System.Boolean boolean12 = .AddComponent<ProjectM.DestroyWhenDisabled>(entity2) //(Entity entity)
		                                                        endif
                                                                
		                                                        local6 += 1
		                                                    endif
                                                            
		                                                endif
                                                        
		                                                local6 += 1

		                                                System.Int32 length3 = entityManager10.Length

		                                                INSN_18467FDFF:
		                                            endif
                                                    

		                                            Unity.Entities.EntityManager entityManager21 = .EntityManager

		                                            Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer3 = .GetBuffer<ProjectM.DropTableBuffer>()
		                                        endif
                                                
		                                        local6 += 1

		                                        System.Int32 length4 = .Length
		                                    endif
                                            

		                                    Unity.Entities.EntityManager entityManager22 = .EntityManager

		                                    System.Boolean boolean13 = .HasComponent<ProjectM.ItemPickup>()

		                                    if (boolean13 == False)
                                                goto INSN_18467FFD0
                                            endif

		                                    Unity.Entities.EntityManager entityManager23 = .EntityManager

		                                    System.Boolean boolean14 = ProjectM.InventoryUtilities.TryGetInventory()

		                                    if (boolean14 == False)
                                                goto INSN_18467FFD0
                                            endif
		                                    ulong local108 = 0

		                                    [instruction error - managed method being called is null]

		                                    [instruction error - managed method being called is null]

		                                    if (boolean14 != False)
                                                goto INSN_18467FFB4
                                            endif

		                                    Unity.Entities.EntityManager entityManager24 = .EntityManager
		                                    //UNKNOWN CLASS OFFSET READ HERE

		                                    System.Boolean boolean15 = ProjectM.InventoryUtilitiesServer.TryMoveItem()

		                                    if (boolean15 != False)
                                                goto INSN_18467FFB4
                                            endif

		                                    INSN_18467FFB4:
		                                    local6 += 1
		                                    local6 += 24

		                                    INSN_18467FFD0:

		                                    if (local17 == 0)
                                                goto INSN_18468014B
                                            endif

		                                    Unity.Entities.EntityManager entityManager25 = .EntityManager

		                                    System.Boolean boolean16 = .HasComponent<Unity.Transforms.Translation>()

		                                    if (boolean16 == False)
                                                goto INSN_1846800E3
                                            endif

		                                    Unity.Entities.EntityManager entityManager26 = .EntityManager

		                                    Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>()
		                                      = componentData4.

		                                    Unity.Entities.EntityManager entityManager27 = .EntityManager
		                                    ProjectM.PrefabGUID inventoryFull_Type = this.sctCollection.InventoryFull_Type
		                                    //UNKNOWN CLASS OFFSET READ HERE

		                                    Unity.Entities.Entity entity3 = ProjectM.ScrollingCombatTextMessage.Create()

		                                    ProjectM.SpawnUtility.DisableSpawned()

		                                    INSN_1846800E3:

		                                    Unity.Entities.EntityManager entityManager28 = .EntityManager

		                                    System.Boolean boolean17 = .HasComponent<ProjectM.PlaySequenceOnPickup>()

		                                    if (boolean17 == False)
                                                goto INSN_1846801CC
                                            endif

		                                    Unity.Entities.EntityManager entityManager29 = .EntityManager

		                                    ProjectM.PlaySequenceOnPickup componentData5 = .GetComponentData<ProjectM.PlaySequenceOnPickup>()

		                                    INSN_18468014B:

		                                    ProjectM.Shared.DestroyUtility.Destroy()

		                                    Unity.Entities.EntityManager entityManager30 = .EntityManager

		                                    System.Boolean boolean18 = .HasComponent<ProjectM.PlaySequenceOnPickup>()

		                                    if (boolean18 == False)
                                                goto INSN_1846801CC
                                            endif

		                                    Unity.Entities.EntityManager entityManager31 = .EntityManager

		                                    ProjectM.PlaySequenceOnPickup componentData6 = .GetComponentData<ProjectM.PlaySequenceOnPickup>()

		                                    INSN_1846801CC:

		                                    [instruction error - managed method being called is null]

		                                    if (componentData6 != 0)
                                                goto INSN_1846803DC
                                            endif

		                                    Unity.Entities.EntityManager entityManager32 = .EntityManager
		                                    Unity.Entities.Entity networkedSequence = this.networkedSequence

		                                    Unity.Entities.Entity entity4 = .Instantiate(networkedSequence) //(Entity srcEntity)

		                                    Unity.Entities.EntityManager entityManager33 = .EntityManager

		                                    [instruction error - managed method being called is null]
		                                    ulong local159 = 0
		                                      = entityManager33.

		                                    [instruction error - managed method being called is null]
		                                      = entityManager33.

		                                    .SetComponentData<ProjectM.Sequencer.SpawnSequenceForEntity>(entity4, local159) //(Entity entity, T componentData)

		                                    Unity.Entities.EntityManager entityManager34 = .EntityManager
		                                    ulong local162 = 0

		                                    Unity.Entities.EntityManager entityManager35 = .EntityManager

		                                    Unity.Transforms.Translation componentData7 = .GetComponentData<Unity.Transforms.Translation>(local162) //(Entity entity)
		                                      = componentData7.

		                                    .SetComponentData<Unity.Transforms.Translation>()

		                                    Unity.Entities.EntityManager entityManager36 = .EntityManager
		                                    ulong local167 = 0

		                                    Unity.Entities.EntityManager entityManager37 = .EntityManager

		                                    Unity.Transforms.Rotation componentData8 = .GetComponentData<Unity.Transforms.Rotation>(local167) //(Entity entity)

		                                    .SetComponentData<Unity.Transforms.Rotation>()

		                                    Unity.Entities.EntityManager entityManager38 = .EntityManager

		                                    ProjectM.SpawnUtility.DisableSpawned(entityManager38, entity4) //(EntityManager entityManager, Entity entity)
		                                endif
                                        
		                                return
		                                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ItemPickupSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupLookupMap = displayClass.itemGroupLookupMap
		this.itemGroupLookupMap = itemGroupLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookupMap = displayClass.itemLookupMap
		this.itemLookupMap = itemLookupMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Entities.Entity sctPrefab = displayClass.sctPrefab
		this.sctPrefab = sctPrefab
		ProjectM.SCTTypeCollection sctCollection = displayClass.sctCollection
		this.sctCollection = sctCollection
		ProjectM.PrefabGUID needExplosives_Type = displayClass.sctCollection.NeedExplosives_Type
		this.sctCollection.NeedExplosives_Type = needExplosives_Type
		ProjectM.PrefabGUID healing_Type = displayClass.sctCollection.Healing_Type
		this.sctCollection.Healing_Type = healing_Type
		ProjectM.PrefabGUID generic_Type = displayClass.sctCollection.Generic_Type
		this.sctCollection.Generic_Type = generic_Type
		ProjectM.PrefabGUID castFailResult_Type = displayClass.sctCollection.CastFailResult_Type
		this.sctCollection.CastFailResult_Type = castFailResult_Type
		ProjectM.PrefabGUID pvPProtectedIN_Type = displayClass.sctCollection.PvPProtectedIN_Type
		this.sctCollection.PvPProtectedIN_Type = pvPProtectedIN_Type
		  = displayClass.
		this. = sctPrefab
		Unity.Entities.Entity networkedSequence = displayClass.networkedSequence
		this.networkedSequence = networkedSequence
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ItemPickupSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupLookupMap = this.itemGroupLookupMap
		displayClass.itemGroupLookupMap = itemGroupLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookupMap = this.itemLookupMap
		displayClass.itemLookupMap = itemLookupMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.Entity sctPrefab = this.sctPrefab
		displayClass.sctPrefab = sctPrefab
		ProjectM.SCTTypeCollection sctCollection = this.sctCollection
		displayClass.sctCollection = sctCollection
		ProjectM.PrefabGUID needExplosives_Type = this.sctCollection.NeedExplosives_Type
		displayClass.sctCollection.NeedExplosives_Type = needExplosives_Type
		ProjectM.PrefabGUID healing_Type = this.sctCollection.Healing_Type
		displayClass.sctCollection.Healing_Type = healing_Type
		ProjectM.PrefabGUID generic_Type = this.sctCollection.Generic_Type
		displayClass.sctCollection.Generic_Type = generic_Type
		ProjectM.PrefabGUID castFailResult_Type = this.sctCollection.CastFailResult_Type
		displayClass.sctCollection.CastFailResult_Type = castFailResult_Type
		ProjectM.PrefabGUID pvPProtectedIN_Type = this.sctCollection.PvPProtectedIN_Type
		displayClass.sctCollection.PvPProtectedIN_Type = pvPProtectedIN_Type
		  = this.
		displayClass. = sctPrefab
		Unity.Entities.Entity networkedSequence = this.networkedSequence
		displayClass.networkedSequence = networkedSequence
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.EntityOwner entityOwner = .For()

		T t = .For()
		  = .

		ProjectM.InteractPickup interactPickup = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_spellOwner._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_interactTarget._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPickupSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ItemPickupSystem componentSystem, ProjectM.ItemPickupSystem/<>c__DisplayClass4_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return


