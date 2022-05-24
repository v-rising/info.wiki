Type: <>c__DisplayClass_TryUseSlot_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)
		    System.Int32 slotIndex = this.slotIndex

		    Unity.Entities.Entity syncedEntityOrNull = entityManager.GetSyncedEntityOrNull()
		    ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem

		    System.Boolean boolean2 = entityManager.TryGetValue()

		    if (boolean2 != False)

		        if (boolean2 <= True)
		            entityManager += constant18

		            .TryToggleEquippable()
		        endif
                
		        return

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.AttachedBuffer>()

		        if (boolean3 == False)
                    goto INSN_1805D50F3
                endif

		        System.Int32 length = entityManager2.Length

		        if (length <= 0)
                    goto INSN_1805D50F3
                endif
		        ulong local19 = 0

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        T item = .Item
		          = .

		        System.Boolean boolean4 = .HasComponent<ProjectM.BuildMenuImpairBuff>(local19) //(Entity entity)

		        if (boolean4 == False)
		             += 1

		            System.Int32 length2 = .Length

		            INSN_1805D50F3:

		            .TryStartBuildingFromInventoryItem()

		            .TryUseItemAtSlot()
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.ActionBarParentMapper/<>c__DisplayClass11_0& displayClass)
		this.<>4__this = constant1
		System.Int32 slotIndex = displayClass.slotIndex
		this.slotIndex = slotIndex
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.ActionBarParentMapper/<>c__DisplayClass11_0& displayClass)
		displayClass.<>4__this = constant1
		System.Int32 slotIndex = this.slotIndex
		displayClass.slotIndex = slotIndex
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0 <>c__DisplayClass_TryUseSlot_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_TryUseSlot_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]
		  = local3.
		  = local3.
		  = local3.
		this._runtimes = local6
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ActionBarParentMapper/ProjectM.UI.<>c__DisplayClass_TryUseSlot_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.ActionBarParentMapper componentSystem, ProjectM.UI.ActionBarParentMapper/<>c__DisplayClass11_0& displayClass)
		this.<>4__this = constant1
		System.Int32 slotIndex = displayClass.slotIndex
		this.slotIndex = slotIndex
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem


