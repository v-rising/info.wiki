Type: UpdateCraftingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateCraftingSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateCraftingSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant6 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateCraftingSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateCraftingSystem
	System.Void <OnUpdate>b__3_0(Unity.Entities.Entity entity, ProjectM.CastleWorkstation& castleWorkstation, ProjectM.EditableTileModel& editableTileModel)
		ulong local5 = 0
		System.Int32 96 = 96

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer = this.GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		System.Int32 length = this.Length

		if (length > 0)

		    T item = this.Item
		      = .
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		    TValue item2 = this.Item
		    ulong local19 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(entity) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.CastleBuilding.CastleHeartConnection componentData = this.GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		          = componentData.

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		        if (boolean2 != False)

		            System.Boolean isProcessing = entityManager4.IsProcessing
		        endif
                

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer2 = this.GetBuffer<ProjectM.StationBonusBuffer>()
		        ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		        System.Single progressSpeedMultiplier = castleWorkstation.GetProgressSpeedMultiplier()
		        ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		        System.Boolean boolean3 = castleWorkstation.HasBloodEssence()

		        if (boolean3 != False)
                    goto INSN_184790D19
                endif

		        if (local19 != 0)
                    goto INSN_184790D29
                endif

		        INSN_184790D19:

		        if (editableTileModel.CanRepair == local5)
                    goto INSN_184790D38
                endif

		        if (boolean3 != False)
                    goto INSN_184790D2E
                endif

		        INSN_184790D29:

		        INSN_184790D2E:

		        INSN_184790D38:

		        Unity.Core.TimeData time = base.Time
		        System.Single local45 = progressSpeedMultiplier * time.DeltaTime

		        if (boolean3 != False)
                    goto INSN_184790D6F
                endif

		        if (local19 != 0)
                    goto INSN_184790E63
                endif

		        INSN_184790D6F:

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer3 = this.GetBuffer<ProjectM.RecipeOutputBuffer>()

		        System.Int32 length2 = this.Length

		        System.Int32 length3 = this.Length
		        System.Int64 local51 = 1
		        System.UInt32 local53 = local51 + 1

		        ..ctor()

		        if (length2 <= 0)
                    goto INSN_184790E16
                endif

		        ProjectM.RecipeOutputBuffer item3 = .Item
		        local5 += 1
		        local5 += 1

		        INSN_184790E16:

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager
		        ProjectM.GameDataSystem _GameDataSystem4 = this._GameDataSystem

		        System.Boolean boolean4 = ProjectM.InventoryUtilities.HasFreeStackSpaceForItems()

		        if (boolean4 != False)
                    goto INSN_184790ECB
                endif

		        INSN_184790E63:

		        entityManager7.set_Item()
		    endif
            
		    return

		    INSN_184790ECB:
		    ulong local61 = 0

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager
		    ProjectM.GameDataSystem _GameDataSystem5 = this._GameDataSystem

		    System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager
		    System.Int64 local74 = 1
		    Unity.Entities.ComponentType[] local75 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressAchievementEventV2>()
		    ulong local77 = 0
		    local75[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local75) //(ComponentType[] types)

		    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		    System.Boolean boolean6 = .AddComponentData<ProjectM.ProgressAchievementEventV2>(entity, local77) //(Entity entity, T componentData)
		     += 8
		    entity += 1

		    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer4 = this.GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()
		     += 

		    System.Int32 length4 = this.Length

		    if (constant72 >= length4)
                goto INSN_184791137
            endif

		    T item4 = this.Item

		    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		    System.Boolean boolean7 = .Exists(entity) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_1847910F2
            endif

		    Unity.Entities.EntityManager entityManager13 = base.EntityManager
		    ulong local95 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(entityManager13, entity, local95) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		    INSN_1847910F2:

		    Unity.Entities.EntityManager entityManager14 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer5 = this.GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()

		    this.RemoveAt()

		    INSN_184791137:

		    System.Int32 length5 = .Length

		    System.String string = System.String.Format("Index out of range when trying to remove/consume Crafting Requirements! Index: {0}, Buffer Length: {1}", buffer5, length5) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    if (constant72 >= )
                goto INSN_184791070
            endif

		    Unity.Entities.EntityManager entityManager15 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer6 = this.GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		    System.Int32 length6 = this.Length

		    T item5 = this.Item
		      = .
		    item5 -= constant84

		    this.set_Item(length6, length6) //(Int32 index, T value)

		    Unity.Entities.EntityManager entityManager16 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer7 = this.GetBuffer<ProjectM.QueuedWorkstationCraftAction>()
		    ulong local111 = 0

		    this.RemoveAt(local111) //(Int32 index)

		    Unity.Entities.EntityManager entityManager17 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer8 = this.GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		    System.Int32 length7 = this.Length

		    if (length7 <= 0)
                goto INSN_184790E92
            endif

		    T item6 = this.Item
		      = .
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateCraftingSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.UpdateCraftingSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant6 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant5

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant6' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateCraftingSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.WorkstationRecipesBuffer>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.QueuedWorkstationCraftAction>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastleWorkstation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EditableTileModel>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Prisonstation>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()


