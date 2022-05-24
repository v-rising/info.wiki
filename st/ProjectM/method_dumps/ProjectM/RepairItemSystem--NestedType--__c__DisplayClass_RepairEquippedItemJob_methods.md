Type: <>c__DisplayClass_RepairEquippedItemJob


	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.RepairEquippedItemEvent& repairItemEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local8 = 0
		ulong local9 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>(local9) //(Entity entity)
		ulong local12 = 0

		System.Boolean isValidEquipmentType = ProjectM.Equipment.IsValidEquipmentType()

		if (isValidEquipmentType != False)

		    ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity(local12) //(EquipmentType equipmentType)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		        if (boolean2 != False)

		            if (boolean2 != False)
		                Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                Unity.Collections.NativeList`1<ProjectM.ItemRepairBuffer> repairCost = .GetRepairCost()

		                ..ctor()

		                System.Int32 length = .Length
		                System.Boolean local44 = this.skipProgressionCheck != local8

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    ProjectM.ItemRepairBuffer item = .Item

		                    .Add(local8) //(T& value)

		                    Unity.Entities.EntityManager entityManager5 = .EntityManager
		                    ProjectM.PrefabGUID local49 = item.Guid
		                    ProjectM.PrefabGUID local50 = item.Guid
		                    //UNKNOWN CLASS OFFSET READ HERE

		                    System.Boolean boolean3 = ProjectM.InventoryUtilities.HasItemInInventory()
		                    local8 += 1

		                    System.Int32 length3 = entityManager5.Length
		                endif
                        

		                if (this.buildCostsDisabled != local8)
                            goto INSN_1846DAB9C
                        endif

		                if (local44 == False)
                            goto INSN_1846DAE0C
                        endif

		                System.Int32 length4 = .Length

		                if (length4 <= 0)
                            goto INSN_1846DAB9C
                        endif

		                ProjectM.RecipeRequirementBuffer item2 = .Item

		                Unity.Entities.EntityManager entityManager6 = .EntityManager
		                  = local8.
		                ProjectM.PrefabGUID local57 = item2.Guid

		                System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()
		                local8 += 1

		                System.Int32 length5 = entityManager6.Length

		                INSN_1846DAB9C:

		                Unity.Entities.EntityManager entityManager7 = .EntityManager

		                System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		                if (boolean5 == False)
                            goto INSN_1846DADDC
                        endif

		                Unity.Entities.EntityManager entityManager8 = .EntityManager

		                .SetComponentData<ProjectM.Shared.Durability>()
		                Unity.Entities.Entity networkedSequence = this.networkedSequence

		                Unity.Entities.Entity entity = .Instantiate(networkedSequence) //(Entity e)
		                  = local8.
		                ulong local68 = 0

		                [instruction error - managed method being called is null]
		                  = local68.

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		                ulong local71 = 0

		                Unity.Entities.EntityManager entityManager9 = .EntityManager
		                  = local8.

		                Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local71) //(Entity entity)
		                  = componentData2.

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		                ulong local75 = 0

		                Unity.Entities.EntityManager entityManager10 = .EntityManager
		                  = local8.

		                Unity.Transforms.Rotation componentData3 = .GetComponentData<Unity.Transforms.Rotation>(local75) //(Entity entity)

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		            endif
                    
		            return

		            INSN_1846DAE0C:
		            ulong local80 = 0

		            Unity.Entities.EntityManager entityManager11 = .EntityManager

		            Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>(local80) //(Entity entity)
		              = componentData4.

		            Unity.Entities.EntityManager entityManager12 = .EntityManager
		            ProjectM.PrefabCollectionSystem prefabCollection = this.prefabCollection
		            EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer

		            Unity.Entities.Entity scrollingCombatTextEventPrefab = prefabCollection.ScrollingCombatTextEventPrefab
		            Unity.Entities.Entity character = fromCharacter.Character
		            ProjectM.PrefabGUID missingMaterials_Type = this.sctCollection.MissingMaterials_Type

		            Unity.Entities.Entity entity2 = ProjectM.ScrollingCombatTextMessage.Create()
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob
	System.Void ReadFromDisplayClass(ProjectM.RepairItemSystem/<>c__DisplayClass7_0& displayClass)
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

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob
	System.Void WriteToDisplayClass(ProjectM.RepairItemSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.<>4__this = constant1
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

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.RepairEquippedItemEvent repairEquippedItemEvent = .For()

		T t = .For()

		ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob <>c__DisplayClass_RepairEquippedItemJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_RepairEquippedItemJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_repairItemEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairItemSystem/ProjectM.<>c__DisplayClass_RepairEquippedItemJob
	System.Void ScheduleTimeInitialize(ProjectM.RepairItemSystem componentSystem, ProjectM.RepairItemSystem/<>c__DisplayClass7_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return


