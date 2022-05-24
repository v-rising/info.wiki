Type: <>c__DisplayClass_DropInventoryItemJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.DropInventoryItemEvent& dropItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0
		Unity.Entities.Entity character = fromCharacter.Character

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.DropInventoryItemSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean2 != False)
		        ProjectM.DropInventoryItemSystem <>4__this2 = this.<>4__this
		        Unity.Entities.Entity character2 = fromCharacter.Character
		        ulong local17 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, local17, entityManager2) //(Entity interactor, Entity inventory, EntityManager entityManager)

		        if (isInteractingWithInventory != False)
		            System.Int32 slotIndex = dropItem.SlotIndex

		            System.Boolean boolean3 = .TryGetValue()

		            if (boolean3 != False)

		                System.Boolean soulBound = .SoulBound

		                if (soulBound == False)
		                    ProjectM.DropInventoryItemSystem <>4__this3 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		                    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityBar_Shared>()

		                    if (boolean4 != False)

		                        System.Boolean isCasting = entityManager3.IsCasting()

		                        if (isCasting != False)
                                    goto INSN_181C2F8F6
                                endif
		                    endif
                            

		                    if ( <= local5)
                                goto INSN_181C2F5DE
                            endif
		                    Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = this.dropImpairedCharacters

		                    [instruction error - managed method being called is null]

		                    if (dropImpairedCharacters != 0)
                                goto INSN_181C2F8F6
                            endif
		                    local5 += 1
		                    local5 += 24

		                    INSN_181C2F5DE:
		                    ulong local35 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (dropImpairedCharacters == 0)
                                goto INSN_181C2F64E
                            endif
		                    ProjectM.DropInventoryItemSystem <>4__this4 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager
		                    ulong local40 = 0

		                    System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryUnequipItem(entityManager4, character, local5, local40) //(EntityManager entityManager, Entity target, Entity item, Nullable`1 commandBuffer)

		                    INSN_181C2F64E:
		                    ProjectM.DropInventoryItemSystem <>4__this5 = this.<>4__this
		                    ulong local43 = 0

		                    Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(local43) //(Entity entity)
		                    ProjectM.DropInventoryItemSystem <>4__this6 = this.<>4__this
		                      = componentData.
		                    ulong local47 = 0

		                    Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		                    Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>(local47) //(Entity entity)
		                    ProjectM.DropInventoryItemSystem <>4__this7 = this.<>4__this
		                    ulong local52 = 0

		                    Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager
		                    System.Int32 slotIndex2 = dropItem.SlotIndex

		                    ProjectM.InventoryUtilitiesServer.ClearSlot(entityManager7, local52, slotIndex2) //(EntityManager entityManager, Entity target, Int32 slotIndex)
		                    ProjectM.DropInventoryItemSystem <>4__this8 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		                    Unity.Entities.Entity entity = <>4__this8.CreateEntity()
		                    ProjectM.DropInventoryItemSystem <>4__this9 = this.<>4__this
		                      = local51 * .
		                      =  * .
		                    ulong local63 = 0

		                    Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		                    ..ctor(local63) //(T value)

		                    ..ctor(local63) //(T value)
		                    ulong local65 = 0

		                    ..ctor(local63) //(T value)

		                    System.Boolean boolean6 = .AddComponentData<ProjectM.DropItemAroundPosition>()
		                endif
                        
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob
	System.Void ReadFromDisplayClass(ProjectM.DropInventoryItemSystem/<>c__DisplayClass6_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.DropInventoryItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = displayClass.itemDataLookup
		this.itemDataLookup = itemDataLookup
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = displayClass.dropImpairedCharacters
		this.dropImpairedCharacters = dropImpairedCharacters
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob
	System.Void WriteToDisplayClass(ProjectM.DropInventoryItemSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.DropInventoryItemSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = this.itemDataLookup
		displayClass.itemDataLookup = itemDataLookup
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = this.dropImpairedCharacters
		displayClass.dropImpairedCharacters = dropImpairedCharacters
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob <>c__DisplayClass_DropInventoryItemJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_DropInventoryItemJob.OriginalLambdaBody()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_dropItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInventoryItemSystem/ProjectM.<>c__DisplayClass_DropInventoryItemJob
	System.Void ScheduleTimeInitialize(ProjectM.DropInventoryItemSystem componentSystem, ProjectM.DropInventoryItemSystem/<>c__DisplayClass6_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.DropInventoryItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = displayClass.itemDataLookup
		this.itemDataLookup = itemDataLookup
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = displayClass.dropImpairedCharacters
		this.dropImpairedCharacters = dropImpairedCharacters
		return


