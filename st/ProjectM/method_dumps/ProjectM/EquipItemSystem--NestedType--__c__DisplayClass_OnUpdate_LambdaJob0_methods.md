Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.EquipItemEvent& equipItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0

		System.Boolean boolean = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		if (boolean == False)

		    .Add()
		    Unity.Entities.Entity character = fromCharacter.Character

		    this.Add()
		    ProjectM.EquipItemSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean2 != False)
		        //UNKNOWN CLASS OFFSET READ HERE
		        ProjectM.EquipItemSystem <>4__this2 = this.<>4__this
		        ulong local18 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.Equippable>(local18) //(Entity entity)

		        if (boolean3 != False)
		            ProjectM.EquipItemSystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		            if (boolean4 != False)

		                if ( > local5)
		                    Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = this.equipmentImpairBuffs

		                    [instruction error - managed method being called is null]

		                    if (equipmentImpairBuffs != 0)
                                goto INSN_1847593FC
                            endif
		                    local5 += 1
		                    local5 += 24
		                endif
                        
		                ProjectM.EquipItemSystem <>4__this4 = this.<>4__this

		                Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		                if (boolean5 == False)
                            goto INSN_184759487
                        endif
		                ProjectM.EquipItemSystem <>4__this5 = this.<>4__this
		                ulong local33 = 0

		                Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                System.Boolean boolean6 = .HasComponent<ProjectM.Shared.Durability>(local33) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_184758F24
                        endif
		                ProjectM.EquipItemSystem <>4__this6 = this.<>4__this

		                Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		                ProjectM.Shared.Durability componentData = <>4__this6.GetComponentData<ProjectM.Shared.Durability>()
		                ulong local40 = 0

		                if (local40 >= constant55)
                            goto INSN_1847593FC
                        endif

		                INSN_184758F24:
		                ProjectM.EquipItemSystem <>4__this7 = this.<>4__this

		                Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		                System.Boolean boolean7 = ProjectM.EquipItemSystem.CanChangeEquipement()

		                if (boolean7 == False)
                            goto INSN_18475942C
                        endif

		                System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped()

		                if (isInventoryEquipped != False)
                            goto INSN_184758FA5
                        endif
		                ProjectM.EquipItemSystem <>4__this8 = this.<>4__this

		                Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		                System.Boolean boolean8 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		                if (boolean8 == False)
                            goto INSN_1847593FC
                        endif

		                INSN_184758FA5:
		                ProjectM.EquipItemSystem <>4__this9 = this.<>4__this

		                Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		                System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		                if (boolean9 == False)
                            goto INSN_1847593FC
                        endif
		                ProjectM.EquipItemSystem <>4__this10 = this.<>4__this

		                Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		                System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		                if (boolean10 == False)
                            goto INSN_1847593FC
                        endif

		                System.Boolean boolean11 = entityManager10.HasComponent<ProjectM.Shared.Durability>()
		                ProjectM.EquipItemSystem <>4__this11 = this.<>4__this
		                  = boolean11.
		                ulong local64 = 0

		                Unity.Entities.EntityManager entityManager11 = <>4__this11.EntityManager

		                System.Boolean boolean12 = .Exists(local64) //(Entity entity)

		                if (boolean12 == False)
                            goto INSN_184759210
                        endif

		                ProjectM.PrefabGUID equipmentItemId = .GetEquipmentItemId(local64) //(EquipmentType equipmentType)
		                ProjectM.EquipItemSystem <>4__this12 = this.<>4__this
		                System.Int32 local71 = equipmentItemId.GuidHash

		                Unity.Entities.World world = <>4__this12.World

		                ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		                if (isInventoryEquipped != False)
                            goto INSN_184759156
                        endif
		                ProjectM.EquipItemSystem <>4__this13 = this.<>4__this

		                Unity.Entities.EntityManager entityManager12 = <>4__this13.EntityManager

		                <>4__this13..ctor()

		                System.Boolean boolean13 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		                INSN_184759156:
		                ProjectM.EquipItemSystem <>4__this14 = this.<>4__this

		                Unity.Entities.EntityManager entityManager13 = <>4__this14.EntityManager

		                System.Boolean boolean14 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		                if (boolean14 == False)
                            goto INSN_18475920D
                        endif
		                ulong local89 = 0

		                [instruction error - managed method being called is null]
		                ulong local90 = 0

		                [instruction error - managed method being called is null]
		                ProjectM.EquipItemSystem <>4__this15 = this.<>4__this
		                  = boolean14.
		                ulong local92 = 0

		                Unity.Entities.EntityManager entityManager14 = <>4__this15.EntityManager

		                .SetComponentData<ProjectM.Equippable>(local92, local90) //(Entity entity, T componentData)

		                INSN_18475920D:
		                ulong local94 = 0

		                INSN_184759210:
		                ProjectM.EquipItemSystem <>4__this16 = this.<>4__this

		                Unity.Entities.EntityManager entityManager15 = <>4__this16.EntityManager

		                System.Boolean boolean15 = ProjectM.InventoryUtilities.TryGetInventory(entityManager15, character, local90) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		                if (boolean15 == False)
                            goto INSN_1847593FC
                        endif
		                ulong local100 = 0

		                [instruction error - managed method being called is null]
		                ProjectM.EquipItemSystem <>4__this17 = this.<>4__this
		                  = boolean15.
		                ulong local102 = 0

		                Unity.Entities.EntityManager entityManager16 = <>4__this17.EntityManager

		                .SetComponentData<ProjectM.Equippable>(local102, local100) //(Entity entity, T componentData)
		                ProjectM.EquipItemSystem <>4__this18 = this.<>4__this
		                ulong local105 = 0

		                Unity.Entities.EntityManager entityManager17 = <>4__this18.EntityManager

		                System.Boolean boolean16 = .AddComponentData<ProjectM.ItemEquipEventData>(local105, local100) //(Entity entity, T componentData)

		                .SetEquipped()
		                ProjectM.EquipItemSystem <>4__this19 = this.<>4__this

		                Unity.Entities.EntityManager entityManager18 = <>4__this19.EntityManager
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant105
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = 
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant105
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = 
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant105
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = 
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant105
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant105
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant106
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant105
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant106
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant105
		                  = entityManager18.
		                  = entityManager18.
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant106
		                <>4__this19._EquipmentImpairedBuffs.__seqno = constant105
		                <>4__this19._EquipmentImpairedBuffs.__seqno = entityManager18
		            endif
                    
		        endif
                
		        return

		        INSN_18475942C:

		        System.Int32 length = .Length

		        Unity.Entities.Entity item = .Item

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_18475947D
                endif

		        .RemoveAt(length) //(Int32 index)

		        INSN_18475947D:

		        INSN_184759487:
		          = fromCharacter.

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.EquipItemSystem/<>c__DisplayClass10_0& displayClass)
		this.characterEquippedThisFrame = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> handledEvents = displayClass.handledEvents
		this.handledEvents = handledEvents
		ProjectM.EquipItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = displayClass.equipmentImpairBuffs
		this.equipmentImpairBuffs = equipmentImpairBuffs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.EquipItemSystem/<>c__DisplayClass10_0& displayClass)
		displayClass.characterEquippedThisFrame = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> handledEvents = this.handledEvents
		displayClass.handledEvents = handledEvents
		ProjectM.EquipItemSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = this.equipmentImpairBuffs
		displayClass.equipmentImpairBuffs = equipmentImpairBuffs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.EquipItemEvent equipItemEvent = .For()

		T t = .For()

		ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_equipItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.EquipItemSystem componentSystem, ProjectM.EquipItemSystem/<>c__DisplayClass10_0& displayClass)
		this.characterEquippedThisFrame = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> handledEvents = displayClass.handledEvents
		this.handledEvents = handledEvents
		ProjectM.EquipItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = displayClass.equipmentImpairBuffs
		this.equipmentImpairBuffs = equipmentImpairBuffs
		return


