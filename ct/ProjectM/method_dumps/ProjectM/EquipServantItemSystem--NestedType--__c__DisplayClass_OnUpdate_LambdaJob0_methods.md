Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.EquipServantItemEvent& equipItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0
		System.Int32 96 = 96

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		    if (boolean2 == False)
		        ProjectM.EquipServantItemSystem <>4__this = this.<>4__this
		        Unity.Entities.Entity character = fromCharacter.Character

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local5, entityManager) //(Entity interactor, Entity inventory, EntityManager entityManager)

		        if (isInteractingWithInventory != False)

		            if ( > local5)
		                Unity.Entities.Entity character2 = fromCharacter.Character

		                System.Boolean boolean3 = Unity.Entities.Entity.op_Equality(character, character2) //(Entity lhs, Entity rhs)

		                if (boolean3 != False)
                            goto INSN_181C36887
                        endif
		                local5 += 1
		                local5 += 24
		            endif
                    
		            ProjectM.EquipServantItemSystem <>4__this2 = this.<>4__this

		            Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		            System.Boolean boolean4 = ProjectM.InventoryUtilities.TryGetInventory()

		            if (boolean4 == False)
                        goto INSN_181C36887
                    endif
		            System.Int32 slotIndex = equipItem.SlotIndex
		            ProjectM.EquipServantItemSystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		            if (boolean5 == False)
                        goto INSN_181C368B8
                    endif
		            ProjectM.EquipServantItemSystem <>4__this4 = this.<>4__this

		            Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		            System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		            if (boolean6 == False)
                        goto INSN_181C36887
                    endif

		            if (boolean6 == True)
                        goto INSN_181C36887
                    endif

		            .Add(local5) //(T& value)

		            .Add(local5) //(T& value)

		            [instruction error - managed method being called is null]

		            if (boolean6 != False)
                        goto INSN_181C364AA
                    endif
		            ProjectM.EquipServantItemSystem <>4__this5 = this.<>4__this

		            Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager
		            System.Int64 local39 = 1

		            System.Boolean boolean7 = ProjectM.InventoryUtilitiesServer.TryRemoveItem(entityManager5, local5, local5, local39, boolean6) //(EntityManager entityManager, Entity target, Entity itemEntity, Int32 stacks, Boolean deleteIfNoStacks)

		            if (boolean7 == False)
                        goto INSN_181C36887
                    endif

		            INSN_181C364AA:
		            ProjectM.EquipServantItemSystem <>4__this6 = this.<>4__this

		            Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		            System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>(entityManager6, local5, local5) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean8 == False)
                        goto INSN_181C36887
                    endif
		            ProjectM.EquipServantItemSystem <>4__this7 = this.<>4__this

		            Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		            System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantEquipment>(entityManager7, local5, local5) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean9 == False)
                        goto INSN_181C36887
                    endif

		            ProjectM.NetworkedEntity equipmentEntity = entityManager7.GetEquipmentEntity(local5) //(EquipmentType equipmentType)
		            ProjectM.EquipServantItemSystem <>4__this8 = this.<>4__this
		            ulong local54 = 0

		            Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		            System.Boolean boolean10 = .Exists(local54) //(Entity entity)

		            if (boolean10 == False)
                        goto INSN_181C36710
                    endif

		            ProjectM.PrefabGUID equipmentItemId = .GetEquipmentItemId(local54) //(EquipmentType equipmentType)
		            ProjectM.EquipServantItemSystem <>4__this9 = this.<>4__this
		            System.Int32 local61 = equipmentItemId.GuidHash

		            Unity.Entities.World world = <>4__this9.World

		            ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		            if (boolean6 != False)
                        goto INSN_181C36659
                    endif
		            ProjectM.EquipServantItemSystem <>4__this10 = this.<>4__this
		            ulong local67 = 0

		            Unity.Entities.EntityManager entityManager9 = <>4__this10.EntityManager
		              = entityManager9.

		            <>4__this10..ctor(local67) //(T value)

		            System.Boolean boolean11 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		            INSN_181C36659:
		            ProjectM.EquipServantItemSystem <>4__this11 = this.<>4__this
		            ulong local76 = 0

		            Unity.Entities.EntityManager entityManager10 = <>4__this11.EntityManager

		            System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>(entityManager10, local76, local5) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean12 == False)
                        goto INSN_181C36710
                    endif
		            ulong local79 = 0

		            [instruction error - managed method being called is null]
		            ulong local80 = 0

		            [instruction error - managed method being called is null]
		            ProjectM.EquipServantItemSystem <>4__this12 = this.<>4__this
		              = boolean12.
		            ulong local82 = 0

		            Unity.Entities.EntityManager entityManager11 = <>4__this12.EntityManager

		            .SetComponentData<ProjectM.Equippable>(local82, local80) //(Entity entity, T componentData)

		            INSN_181C36710:
		            ulong local84 = 0

		            [instruction error - managed method being called is null]
		            ProjectM.EquipServantItemSystem <>4__this13 = this.<>4__this
		              = entityManager11.

		            Unity.Entities.EntityManager entityManager12 = <>4__this13.EntityManager

		            .SetComponentData<ProjectM.Equippable>(local5, local84) //(Entity entity, T componentData)
		            ProjectM.EquipServantItemSystem <>4__this14 = this.<>4__this
		            ulong local89 = 0

		            Unity.Entities.EntityManager entityManager13 = <>4__this14.EntityManager

		            System.Boolean boolean13 = .AddComponentData<ProjectM.ItemEquipEventData>(local89, local84) //(Entity entity, T componentData)

		            .SetEquipped()
		            ProjectM.EquipServantItemSystem <>4__this15 = this.<>4__this

		            Unity.Entities.EntityManager entityManager14 = <>4__this15.EntityManager

		            .SetComponentData<ProjectM.ServantEquipment>(local5, local5) //(Entity entity, T componentData)
		        endif
                
		    endif
            
		endif
        
		return

		INSN_181C368B8:
		  = fromCharacter.

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.EquipServantItemSystem/<>c__DisplayClass4_0& displayClass)
		this.networkIdToEntityMap = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> characterEquippedThisFrame = displayClass.characterEquippedThisFrame
		this.characterEquippedThisFrame = characterEquippedThisFrame
		ProjectM.EquipServantItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = displayClass.equipmentImpairedBuffs
		this.equipmentImpairedBuffs = equipmentImpairedBuffs
		Unity.Collections.NativeList`1<Unity.Entities.Entity> handledEvents = displayClass.handledEvents
		this.handledEvents = handledEvents
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.EquipServantItemSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> characterEquippedThisFrame = this.characterEquippedThisFrame
		displayClass.characterEquippedThisFrame = characterEquippedThisFrame
		ProjectM.EquipServantItemSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = this.equipmentImpairedBuffs
		displayClass.equipmentImpairedBuffs = equipmentImpairedBuffs
		Unity.Collections.NativeList`1<Unity.Entities.Entity> handledEvents = this.handledEvents
		displayClass.handledEvents = handledEvents
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_equipItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.EquipServantItemSystem componentSystem, ProjectM.EquipServantItemSystem/<>c__DisplayClass4_0& displayClass)
		this.networkIdToEntityMap = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> characterEquippedThisFrame = displayClass.characterEquippedThisFrame
		this.characterEquippedThisFrame = characterEquippedThisFrame
		ProjectM.EquipServantItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = displayClass.equipmentImpairedBuffs
		this.equipmentImpairedBuffs = equipmentImpairedBuffs
		Unity.Collections.NativeList`1<Unity.Entities.Entity> handledEvents = displayClass.handledEvents
		this.handledEvents = handledEvents
		return


