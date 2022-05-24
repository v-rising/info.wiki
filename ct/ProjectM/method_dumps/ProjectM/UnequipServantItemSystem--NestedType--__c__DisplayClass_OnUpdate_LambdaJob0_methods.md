Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.UnequipServantItemEvent& unequipItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		System.Int32 96 = 96

		this.Add(local4) //(T& value)

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetValue()

		    System.Boolean boolean3 = ProjectM.ServantEquipment.CanEquip()

		    if (boolean3 != False)
		        ProjectM.UnequipServantItemSystem <>4__this = this.<>4__this
		        Unity.Entities.Entity character = fromCharacter.Character
		        ulong local13 = 0

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local13, entityManager) //(Entity interactor, Entity inventory, EntityManager entityManager)
		        ProjectM.UnequipServantItemSystem <>4__this2 = this.<>4__this
		        Unity.Entities.Entity character2 = fromCharacter.Character
		        ulong local19 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean isInteractingWithInventory2 = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, local19, entityManager2) //(Entity interactor, Entity inventory, EntityManager entityManager)

		        if (isInteractingWithInventory != isInteractingWithInventory2)
		            ulong local23 = 0

		            if ( > local23)
		                ulong local24 = 0
		                Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = this.equipmentImpairedBuffs

		                [instruction error - managed method being called is null]

		                if (equipmentImpairedBuffs != 0)
                            goto INSN_181D092F5
                        endif
		                local23 += 1
		                local24 += 24
		            endif
                    
		            ProjectM.UnequipServantItemSystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantEquipment>()

		            if (boolean4 == False)
                        goto INSN_181D092F5
                    endif

		            ProjectM.PrefabGUID equipmentItemId = entityManager3.GetEquipmentItemId()
		            ulong local34 = 0
		            System.Int32 local35 = equipmentItemId.GuidHash

		            [instruction error - managed method being called is null]
		            System.Int32 local37 = equipmentItemId.GuidHash

		            [instruction error - managed method being called is null]

		            if (equipmentItemId != 0)
                        goto INSN_181D092F5
                    endif
		            ProjectM.UnequipServantItemSystem <>4__this4 = this.<>4__this
		            ProjectM.GameDataSystem _GameDataSystem = <>4__this4._GameDataSystem
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		            ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		            ProjectM.UnequipServantItemSystem <>4__this5 = this.<>4__this
		            System.Int32 version = equipmentEntity._Entity.Version

		            Unity.Entities.EntityManager entityManager4 = <>4__this5.EntityManager
		            ulong local47 = 0
		            System.Int32 toSlotIndex = unequipItem.ToSlotIndex

		            System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryUnequipAndAddServantItem()
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UnequipServantItemSystem/<>c__DisplayClass5_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.UnequipServantItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = displayClass.equipmentImpairedBuffs
		this.equipmentImpairedBuffs = equipmentImpairedBuffs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UnequipServantItemSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.UnequipServantItemSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = this.equipmentImpairedBuffs
		displayClass.equipmentImpairedBuffs = equipmentImpairedBuffs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		T t2 = .For()

		ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_unequipItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipServantItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UnequipServantItemSystem componentSystem, ProjectM.UnequipServantItemSystem/<>c__DisplayClass5_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.UnequipServantItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = displayClass.equipmentImpairedBuffs
		this.equipmentImpairedBuffs = equipmentImpairedBuffs
		return


