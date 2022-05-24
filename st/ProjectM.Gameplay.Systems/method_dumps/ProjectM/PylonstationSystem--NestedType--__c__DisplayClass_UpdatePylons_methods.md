Type: <>c__DisplayClass_UpdatePylons


	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Pylonstation& station, ProjectM.UserOwner& user)
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.EntityManager local7 = .EntityManager
		ulong local8 = 0

		System.Boolean local9 = ProjectM.InventoryUtilities.TryGetInventory()

		if (local9 != False)
		    Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> local10 = this.pylonsMap
		      = user.
		    ulong local11 = 0

		    Unity.Entities.Entity local12 = NativeHashMapExtensions.GetValueOrDefault<Unity.Entities.Entity, System.Int32>()
		    ulong local13 = 0
		    System.Int64 local14 = 0x33685D64
		    station.PylonCount = local12

		    System.Int32 local15 = ProjectM.InventoryUtilities.GetItemAmount()
		    ulong local16 = 0

		    System.Boolean local17 = station.IsProcessing
		    ulong local18 = 0

		    Unity.Entities.EntityManager local19 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationUpgradesBuffer> local20 = .GetBuffer<ProjectM.PylonstationUpgradesBuffer>()

		    System.Int32 local21 = .Length
		    ulong local22 = 0
		    System.Int64 local24 = 0x33685D64

		    System.Int32 local25 = ProjectM.InventoryUtilities.GetItemAmount()
		    ulong local26 = 0

		    Unity.Entities.EntityManager local27 = .EntityManager
		    ulong local28 = 0

		    System.Int32 local29 = ProjectM.InventoryUtilities.GetItemSlots(local27, entity) //(EntityManager entityManager, Entity inventoryTarget)
		    local21 += 1
		    local21 += local29
		    System.Int64 local30 = local21 * 250
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.Int64 local31 = 0x33685D64

		    System.Boolean local32 = local27.TryGetValue(local31, local28) //(TKey key, TValue& item)

		    if (local32 != False)
		        System.Int64 local33 = local30 * local21
		    endif
            
		    station.FuelPercentage = 
		    ulong local34 = 0

		    Unity.Entities.EntityManager local35 = .EntityManager

		    System.Boolean local36 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeart>(local35, entity, local28) //(EntityManager entityManager, Entity entity, T& component)

		    if (local36 == False)
                goto INSN_18069A180
            endif

		    if (local36 <= False)
                goto INSN_18069A180
            endif
		    station.State = 3

		    INSN_18069A180:
		    ulong local37 = 0

		    Unity.Entities.EntityManager local38 = .EntityManager

		    System.Boolean local39 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeart>(local38, entity, local28) //(EntityManager entityManager, Entity entity, T& component)

		    if (local39 == False)
                goto INSN_18069A1C7
            endif

		    if (local39 <= False)
                goto INSN_18069A1C7
            endif
		    station.State = 2

		    INSN_18069A1C7:
		    ulong local40 = 0

		    [instruction error - managed method being called is null]
		    ulong local41 = 0

		    [instruction error - managed method being called is null]

		    if (local39 == False)
                goto INSN_18069A4B9
            endif
		    ulong local42 = 0

		    Unity.Entities.EntityManager local43 = .EntityManager

		    ProjectM.StationServants local44 = .GetComponentData<ProjectM.StationServants>(entity) //(Entity entity)
		    ProjectM.ServantType local45 = local44.Servants
		    ulong local46 = 0

		    Unity.Entities.EntityManager local47 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> local48 = .GetBuffer<ProjectM.RefinementstationRecipesBuffer>()
		    ulong local49 = 0

		    Unity.Entities.EntityManager local50 = .EntityManager
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> local51 = this.recipeHashLookupMap
		    System.Int32 local52 = local45.value__

		    ..ctor(local52) //(T value)
		    System.Boolean local53 = this.skipBloodEssenceRequirement
		    System.Boolean local54 = this.skipProgressionCheck

		    ProjectM.PrefabGUID local57 = ProjectM.InventoryUtilities.GetMatchingRecipe()
		    ulong local58 = 0
		    System.Int32 local59 = local57.GuidHash

		    [instruction error - managed method being called is null]
		    ulong local60 = 0
		    System.Int32 local61 = local57.GuidHash

		    [instruction error - managed method being called is null]

		    if (local57 != 0)
                goto INSN_18069A2F5
            endif
		    station.State = local5

		    INSN_18069A2F5:

		    TValue local62 = local59.Item
		    ulong local64 = 0

		    Unity.Entities.EntityManager local65 = .EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> local66 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()
		    System.Int64 local67 = 2

		    Unity.Collections.NativeArray`1<T> local68 = .ToNativeArray()

		    if (local68 <= 0)
                goto INSN_18069A49C
            endif
		    ulong local70 = 0

		    Unity.Entities.EntityManager local71 = .EntityManager

		    ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		    if ( <= 0)
                goto INSN_18069A48A
            endif
		    ulong local75 = 0

		    System.String local76 = System.String.Format("Pylonstation - Tried to remove {0} stack(s), but failed to remove: {1}", local71, local71) //(String format, Object arg0, Object arg1)
		    ulong local77 = 0

		    UnityEngine.Debug.LogWarning(local76) //(Object message)

		    INSN_18069A48A:
		    local5 += 1

		    INSN_18069A49C:
		    ulong local78 = 0

		    System.Boolean local79 = station.IsProcessing
		    ulong local80 = 0

		    if (local79 != False)
                goto INSN_18069A4B1
            endif
		    station.Progress = local80

		    INSN_18069A4B1:
		    station.CurrentRecipeGuid = local59

		    INSN_18069A4B9:
		    station.State = 1
		    ulong local81 = 0

		    System.Boolean local82 = station.IsProcessing
		    System.Boolean local83 = local82 != "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x120}"
		    station.ChangedStateThisFrame = local83
		    ProjectM.PylonstationState local84 = station.State

		    if (local84 <= 1)
                goto INSN_18069A66C
            endif
		    ulong local85 = 0

		    System.Boolean local86 = station.IsProcessing

		    if (local86 != False)
                goto INSN_18069A503
            endif
		    station.Progress = local80
		    station.State = local80

		    INSN_18069A503:

		    TValue local87 = station.Item
		    Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData> local89 = this.pylonPenalties
		    System.Int32 local90 = station.PylonCount
		    ulong local91 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons
	System.Void ReadFromDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		ProjectM.PylonstationSystem local2 = displayClass.<>4__this
		this.<>4__this = local2
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> local3 = displayClass.pylonsMap
		this.pylonsMap = local3
		System.Double local4 = displayClass.serverTime
		this.serverTime = local4
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> local5 = displayClass.recipeHashLookupMap
		this.recipeHashLookupMap = local5
		System.Boolean local6 = displayClass.skipProgressionCheck
		this.skipProgressionCheck = local6
		System.Boolean local7 = displayClass.skipBloodEssenceRequirement
		this.skipBloodEssenceRequirement = local7
		Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData> local8 = displayClass.pylonPenalties
		this.pylonPenalties = local8



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons
	System.Void WriteToDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> local2 = this.pylonsMap
		displayClass.pylonsMap = local2
		System.Double local3 = this.serverTime
		displayClass.serverTime = local3
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> local4 = this.recipeHashLookupMap
		displayClass.recipeHashLookupMap = local4
		System.Boolean local5 = this.skipProgressionCheck
		displayClass.skipProgressionCheck = local5
		System.Boolean local6 = this.skipBloodEssenceRequirement
		displayClass.skipBloodEssenceRequirement = local6
		Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData> local7 = this.pylonPenalties
		displayClass.pylonPenalties = local7



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		System.Int32 96 = 96
		System.Int32 96 = 96
		ulong local5 = 0

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .

		T t2 = .For()
		  = .

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons <>c__DisplayClass_UpdatePylons = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_UpdatePylons.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_station._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdatePylons
	System.Void ScheduleTimeInitialize(ProjectM.PylonstationSystem componentSystem, ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return


