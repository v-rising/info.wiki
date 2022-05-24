Type: <>c__DisplayClass_DropItemsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.DropItemAtSlotEvent& dropItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		Unity.Entities.Entity character = fromCharacter.Character
		ulong local9 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, character, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.CanFly>(character) //(Entity entity)

		    if (boolean2 != False)
		        ulong local17 = 0

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        ProjectM.CanFly componentData = .GetComponentData<ProjectM.CanFly>(local17) //(Entity entity)

		        System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()

		        if (boolean3 != False)
                    goto INSN_181C30231
                endif
		    endif
            

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityBar_Shared>()

		    if (boolean4 == False)
                goto INSN_181C2FF80
            endif

		    System.Boolean isCasting = entityManager4.IsCasting()

		    if (isCasting != False)
                goto INSN_181C30231
            endif

		    INSN_181C2FF80:

		    if ( <= local9)
                goto INSN_181C2FFCF
            endif
		    Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = this.dropImpairedCharacters

		    [instruction error - managed method being called is null]

		    if (dropImpairedCharacters != 0)
                goto INSN_181C30231
            endif
		    local9 += 1
		    local9 += 24

		    INSN_181C2FFCF:
		    ulong local34 = 0

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local34) //(Entity entity)
		      = componentData2.

		    if ( <= constant37)
                goto INSN_181C30231
            endif

		    System.Boolean boolean5 = .TryGetValue()

		    if (boolean5 == False)
                goto INSN_181C30231
            endif

		    System.Boolean soulBound = .SoulBound

		    if (soulBound != False)
                goto INSN_181C30231
            endif

		    Unity.Entities.EntityManager entityManager6 = .EntityManager

		    System.Boolean boolean6 = .HasComponent<ProjectM.Equippable>()

		    if (boolean6 == False)
                goto INSN_181C3010D
            endif

		    Unity.Entities.EntityManager entityManager7 = .EntityManager
		    ulong local45 = 0

		    System.Boolean boolean7 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()

		    INSN_181C3010D:

		    Unity.Entities.EntityManager entityManager8 = .EntityManager

		    ProjectM.InventoryUtilitiesServer.ClearSlot()

		    Unity.Entities.EntityManager entityManager9 = .EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()
		    ulong local54 = 0

		    Unity.Entities.EntityManager entityManager10 = .EntityManager

		    ..ctor(local54) //(T value)

		    ..ctor(local54) //(T value)

		    System.Boolean boolean8 = .AddComponentData<ProjectM.DropItemAroundPosition>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob
	System.Void ReadFromDisplayClass(ProjectM.DropItemSystem/<>c__DisplayClass5_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = displayClass.dropImpairedCharacters
		this.dropImpairedCharacters = dropImpairedCharacters
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = displayClass.itemDataLookup
		this.itemDataLookup = itemDataLookup
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob
	System.Void WriteToDisplayClass(ProjectM.DropItemSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = this.dropImpairedCharacters
		displayClass.dropImpairedCharacters = dropImpairedCharacters
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = this.itemDataLookup
		displayClass.itemDataLookup = itemDataLookup
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.DropItemAtSlotEvent dropItemAtSlotEvent = .For()

		T t = .For()

		ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob <>c__DisplayClass_DropItemsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_DropItemsJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_dropItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemSystem/ProjectM.<>c__DisplayClass_DropItemsJob
	System.Void ScheduleTimeInitialize(ProjectM.DropItemSystem componentSystem, ProjectM.DropItemSystem/<>c__DisplayClass5_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> dropImpairedCharacters = displayClass.dropImpairedCharacters
		this.dropImpairedCharacters = dropImpairedCharacters
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup = displayClass.itemDataLookup
		this.itemDataLookup = itemDataLookup
		return


