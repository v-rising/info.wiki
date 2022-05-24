Type: <>c__DisplayClass_RepairItemJob


	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.RepairItemEvent& repairItemEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local6 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGetValue()

		    if (boolean2 != False)
		        ProjectM.RepairItemSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean boolean3 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		        if (boolean3 != False)
		            ProjectM.RepairItemSystem <>4__this2 = this.<>4__this
		            Unity.Entities.Entity character = fromCharacter.Character

		            Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		            System.Boolean isInteractingWithWorkstation = ProjectM.ClientEventValidation.IsInteractingWithWorkstation(character, local6, entityManager2) //(Entity interactor, Entity workstation, EntityManager entityManager)
		            ProjectM.RepairItemSystem <>4__this3 = this.<>4__this
		            Unity.Entities.Entity character2 = fromCharacter.Character

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, local6, entityManager3) //(Entity interactor, Entity inventory, EntityManager entityManager)

		            if (isInteractingWithWorkstation != isInteractingWithInventory)
		                ProjectM.RepairItemSystem <>4__this4 = this.<>4__this

		                Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                System.Boolean boolean4 = ProjectM.InventoryUtilities.TryGetInventory()

		                if (boolean4 != False)

		                    System.Boolean boolean5 = ProjectM.InventoryUtilities.TryGetItemAtSlot()

		                    if (boolean5 != False)
		                        ProjectM.RepairItemSystem <>4__this5 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                        System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		                        if (boolean6 != False)

		                            if (boolean6 != False)
		                                ulong local38 = 0

		                                [instruction error - managed method being called is null]
		                                ProjectM.RepairItemSystem <>4__this6 = this.<>4__this
		                                ulong local41 = 0

		                                Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		                                Unity.Collections.NativeList`1<ProjectM.ItemRepairBuffer> repairCost = <>4__this6.GetRepairCost(local41, local38) //(NativeHashMap`2 prefabLookupMap, EntityManager entityManager)

		                                <>4__this6..ctor(2) //(Allocator allocator)

		                                System.Int32 length = <>4__this6.Length
		                                System.Boolean local45 = this.skipProgressionCheck != local6

		                                System.Int32 length2 = <>4__this6.Length

		                                if (length2 > 0)

		                                    ProjectM.ItemRepairBuffer item = <>4__this6.Item

		                                    <>4__this6.Add(local6) //(T& value)
		                                    ProjectM.RepairItemSystem <>4__this7 = this.<>4__this

		                                    Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager
		                                    ProjectM.PrefabGUID local51 = item.Guid
		                                    ProjectM.PrefabGUID local52 = item.Guid
		                                      = <>4__this7.

		                                    System.Boolean boolean7 = ProjectM.InventoryUtilities.HasItemInInventory()

		                                    if (boolean7 == False)

		                                        Unity.Entities.EntityManager entityManager8 = entityManager7.EntityManager
		                                        ProjectM.PrefabGUID local57 = item.Guid
		                                          = entityManager7.

		                                        System.Boolean boolean8 = ProjectM.InventoryUtilities.HasItemInInventory2()
		                                    endif
                                            
		                                    local6 += 1

		                                    System.Int32 length3 = entityManager7.Length
		                                endif
                                        

		                                if (this.buildCostsDisabled != local6)
                                            goto INSN_1846DBA2F
                                        endif

		                                if (local45 == False)
                                            goto INSN_1846DB932
                                        endif

		                                System.Int32 length4 = <>4__this6.Length

		                                if (length4 <= 0)
                                            goto INSN_1846DBA37
                                        endif

		                                ProjectM.RecipeRequirementBuffer item2 = <>4__this6.Item
		                                ProjectM.RepairItemSystem <>4__this8 = this.<>4__this

		                                if (local45 != False)
                                            goto INSN_1846DB88F
                                        endif

		                                Unity.Entities.EntityManager entityManager9 = <>4__this8.EntityManager
		                                  = local6.
		                                ProjectM.PrefabGUID local65 = item2.Guid

		                                System.Boolean boolean9 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		                                INSN_1846DB88F:
		                                ulong local67 = 0

		                                Unity.Entities.EntityManager entityManager10 = entityManager9.EntityManager
		                                ProjectM.PrefabGUID local70 = item2.Guid

		                                ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()
		                                ProjectM.RepairItemSystem <>4__this9 = this.<>4__this

		                                Unity.Entities.EntityManager entityManager11 = <>4__this9.EntityManager
		                                  = local6.
		                                ProjectM.PrefabGUID local74 = item2.Guid

		                                ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()
		                                local6 += 1

		                                System.Int32 length5 = entityManager11.Length

		                                INSN_1846DB932:
		                                ProjectM.RepairItemSystem <>4__this10 = this.<>4__this

		                                Unity.Entities.EntityManager entityManager12 = <>4__this10.EntityManager
		                                  = local6.

		                                Unity.Transforms.Translation componentData = <>4__this10.GetComponentData<Unity.Transforms.Translation>()
		                                ProjectM.RepairItemSystem <>4__this11 = this.<>4__this
		                                  = componentData.

		                                Unity.Entities.EntityManager entityManager13 = <>4__this11.EntityManager
		                                ProjectM.PrefabCollectionSystem prefabCollection = this.prefabCollection

		                                Unity.Entities.Entity scrollingCombatTextEventPrefab = prefabCollection.ScrollingCombatTextEventPrefab
		                                  = local6.
		                                ProjectM.PrefabGUID missingMaterials_Type = this.sctCollection.MissingMaterials_Type

		                                Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		                            endif
                                    
		                        endif
                                
		                        return

		                        INSN_1846DBA2F:

		                        INSN_1846DBA37:
		                        ProjectM.RepairItemSystem <>4__this12 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager14 = <>4__this12.EntityManager

		                        System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		                        if (boolean10 == False)
                                    goto INSN_1846DB9F7
                                endif
		                        ProjectM.RepairItemSystem <>4__this13 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager15 = <>4__this13.EntityManager

		                        .SetComponentData<ProjectM.Shared.Durability>()
		                        Unity.Entities.Entity networkedSequence = this.networkedSequence

		                        Unity.Entities.Entity entity2 = .Instantiate(networkedSequence) //(Entity e)
		                        ulong local101 = 0

		                        if ( != 0)
                                    goto INSN_1846DBB0B
                                endif

		                        INSN_1846DBB0B:

		                        [instruction error - managed method being called is null]
		                          = local101.

		                        .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                        [instruction error - managed method being called is null]
		                        ProjectM.RepairItemSystem <>4__this14 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager16 = <>4__this14.EntityManager

		                        Unity.Transforms.Translation componentData2 = <>4__this14.GetComponentData<Unity.Transforms.Translation>()
		                          = componentData2.

		                        .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                        [instruction error - managed method being called is null]
		                        ProjectM.RepairItemSystem <>4__this15 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager17 = <>4__this15.EntityManager

		                        Unity.Transforms.Rotation componentData3 = <>4__this15.GetComponentData<Unity.Transforms.Rotation>()

		                        .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                        [instruction error - managed method being called is null]
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob
	System.Void ReadFromDisplayClass(ProjectM.RepairItemSystem/<>c__DisplayClass7_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.RepairItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		this.skipProgressionCheck = skipProgressionCheck
		System.Boolean buildCostsDisabled = displayClass.buildCostsDisabled
		this.buildCostsDisabled = buildCostsDisabled
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		ProjectM.PrefabCollectionSystem prefabCollection = displayClass.prefabCollection
		this.prefabCollection = prefabCollection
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
		this. = buildCostsDisabled
		Unity.Entities.Entity networkedSequence = displayClass.networkedSequence
		this.networkedSequence = networkedSequence
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob
	System.Void WriteToDisplayClass(ProjectM.RepairItemSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.RepairItemSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		System.Boolean skipProgressionCheck = this.skipProgressionCheck
		displayClass.skipProgressionCheck = skipProgressionCheck
		System.Boolean buildCostsDisabled = this.buildCostsDisabled
		displayClass.buildCostsDisabled = buildCostsDisabled
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		ProjectM.PrefabCollectionSystem prefabCollection = this.prefabCollection
		displayClass.prefabCollection = prefabCollection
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
		displayClass. = buildCostsDisabled
		Unity.Entities.Entity networkedSequence = this.networkedSequence
		displayClass.networkedSequence = networkedSequence
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		T t2 = .For()

		ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob <>c__DisplayClass_RepairItemJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_RepairItemJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_repairItemEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairItemJob
	System.Void ScheduleTimeInitialize(ProjectM.RepairItemSystem componentSystem, ProjectM.RepairItemSystem/<>c__DisplayClass7_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return


