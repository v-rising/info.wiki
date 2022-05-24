Type: SpawnCharacterSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerGameSettingsAccessor = constant18

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.SpawnBarrier existingSystem3 = world3.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.ProgressionDependencySystem existingSystem5 = world5.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem5

		Unity.Entities.World world6 = base.World

		ProjectM.CollisionSystem existingSystem6 = world6.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem6

		Unity.Entities.World world7 = base.World

		ProjectM.Terrain.ChunkObjectManager existingSystem7 = world7.GetExistingSystem<ProjectM.Terrain.ChunkObjectManager>()
		this._ChunkObjectManager = existingSystem7
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnCharacter>()
		local25[0] = componentType

		[instruction error - managed method being called is null]
		this._SpawnCharacterQuery = constant47
		Unity.Entities.ComponentType[] local28 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunk>()
		local28[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainTag>()
		local28[1] = componentType3

		[instruction error - managed method being called is null]
		this._TerrainQuery = constant55

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		Unity.Entities.EntityQuery _SpawnCharacterQuery = this._SpawnCharacterQuery
		this._WorldFrame = constant59

		base.RequireForUpdate(_SpawnCharacterQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _TerrainQuery = this._TerrainQuery

		base.RequireForUpdate(_TerrainQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void OnUpdate()
		System.Int64 local1 = 0x47F0
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 136
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 376
		ulong local10 = 0
		System.Int64 local11 = 376
		ulong local12 = 0
		ulong local13 = 0
		System.Int64 local14 = 224
		ulong local15 = 0
		ulong local16 = 0
		System.Int64 local17 = 376
		ulong local18 = 0
		System.Int64 local19 = 688
		ulong local20 = 0
		ulong local21 = 0
		System.Int64 local22 = 376
		ulong local23 = 0
		System.Int64 local24 = 0x5E8
		ulong local25 = 0
		ulong local26 = 0
		System.Int64 local27 = 680
		ulong local28 = 0
		System.Int64 local29 = 320
		ProjectM.Terrain.TerrainManager local30 = this._TerrainManager
		ulong local31 = 0

		System.Boolean local32 = local30.IsWorldInitialized

		if (local32 != False)
		    ulong local33 = 0

		    base.CompleteDependency()

		    ProjectM.WorldFrame local34 = .GetSingleton()
		    ulong local35 = 0

		    System.Boolean local36 = base.HasSingleton<ProjectM.ServerTime>()

		    if (local36 != False)

		        ProjectM.ServerTime local37 = .GetSingleton<ProjectM.ServerTime>()
		    endif
            
		    ProjectM.Terrain.ChunkObjectManager local38 = this._ChunkObjectManager
		    ulong local39 = 0

		    Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> local40 = .GetNetherSpawnPositionsAsync()
		    ulong local42 = 0

		    .Complete()
		    ProjectM.PrefabCollectionSystem local43 = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> local44 = local43._PrefabGuidToEntityMap
		    ProjectM.SpawnBarrier local45 = this._SpawnBarrier
		    ulong local46 = 0

		    [instruction error - managed method being called is null]
		    ulong local48 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    ProjectM.Terrain.TerrainManager local49 = this._TerrainManager
		    ulong local50 = 0

		    ProjectM.Terrain.TerrainChunkLookup local51 = .GetChunksAndComplete()
		    ProjectM.CollisionSystem local53 = this._CollisionSystem
		    ulong local54 = 0

		    Unity.Physics.CollisionWorld local55 = local53.GetCollisionWorldAndComplete()
		    Unity.Physics.Broadphase local56 = local55.Broadphase
		      = local55.
		      = local55.
		      = local55.
		      = local55.
		      = local55.
		      = local55.
		    Unity.Physics.Broadphase local57 = local55.Broadphase
		      = local55.
		      = local55.
		      = local55.
		      = local55.
		      = local55.
		    System.Int64 local58 = 3

		    ..ctor()

		    System.Boolean local59 = base.HasSingleton<ProjectM.QuickStartup>()
		    ulong local60 = 0

		    Unity.Mathematics.Random local61 = ProjectM.RandomHelper.Create()
		    ulong local62 = 0
		    ulong local63 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    ulong local64 = 0

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local65 = base.Entities
		    ulong local66 = 0
		    System.Int64 local67 = 680
		    ulong local68 = 0

		    .ScheduleTimeInitialize()
		    ulong local69 = 0

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery local70 = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local71 = ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    ulong local72 = 0
		    Unity.Profiling.ProfilerMarker local73 = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		    System.Int64 local75 = 1
		    ulong local76 = 0
		    ulong local77 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (local75 != 0)
                goto INSN_180B81245
            endif

		    if (local75 == 0)
                goto INSN_180B7E965
            endif
		    System.UInt32 local78 = local75 - 1

		    INSN_180B7E965:
		    ulong local79 = 0

		    .WriteToDisplayClass()
		    ulong local80 = 0

		    Unity.Entities.EntityManager local81 = .EntityManager
		    ulong local82 = 0

		    [instruction error - managed method being called is null]
		    ulong local83 = 0

		    .Dispose()
		    ulong local84 = 0
		    ulong local85 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)
		    ulong local86 = 0

		    Unity.Entities.Entity local87 = .HideCharacterBuff
		    ulong local88 = 0
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> local89 = .ToEntityArray(local86) //(Allocator allocator)
		    System.Int64 local91 = 3

		    Unity.Collections.NativeArray`1<ProjectM.SpawnCharacter> local92 = .ToComponentDataArray<ProjectM.SpawnCharacter>(local86) //(Allocator allocator)

		    if (local76 >= )
                goto INSN_180B7FDE2
            endif
		    System.Int64 local94 = local76 * 136

		    if (local93 == 0)
                goto INSN_180B7FDD4
            endif
		    ulong local95 = 0

		    Unity.Entities.EntityManager local96 = .EntityManager

		    ProjectM.Network.User local97 = .GetComponentData<ProjectM.Network.User>()
		    ProjectM.NetworkedEntity local99 = local97.LocalCharacter
		    System.UInt64 local100 = local97.PlatformId
		      = local97.
		    System.Byte local101 = local97.CharacterName.bytes.offset0016.byte0002
		    System.Byte local102 = local97.CharacterName.bytes.offset0032.byte0002
		    System.Byte local103 = local97.CharacterName.bytes.byte0050
		      = local97.
		    ulong local104 = 0

		    Unity.Entities.EntityManager local105 = .EntityManager

		    Unity.Transforms.Translation local106 = .GetComponentData<Unity.Transforms.Translation>()
		      = local106.
		    ulong local107 = 0

		    ProjectM.Terrain.TerrainChunk local108 = ProjectM.Terrain.TerrainChunk.FromPosition()
		    ulong local109 = 0

		    System.Boolean local110 = .IsCoreChunkLoaded(local108) //(TerrainChunk coordinate)
		    System.Boolean local111 = constant167 < 

		    if (local110 == False)
                goto INSN_180B7FA6D
            endif
		    local110 = local111

		    if (local110 != False)
                goto INSN_180B7FA6D
            endif
		    ulong local112 = 0

		    Unity.Entities.EntityManager local113 = .EntityManager

		    System.Boolean local114 = .HasComponent<ProjectM.FadeToBlack_Manual>()

		    if (local114 == False)
                goto INSN_180B7EED0
            endif
		    ulong local115 = 0

		    Unity.Entities.EntityManager local116 = .EntityManager

		    ProjectM.FadeToBlack_Manual local117 = .GetComponentData<ProjectM.FadeToBlack_Manual>()

		    if (constant180 == 2)
                goto INSN_180B7EDFA
            endif
		    ulong local123 = 0

		    System.String local124 = System.String.Format("User {0} (Character: {1}) has begun its spawn fadeout!", local100, local100) //(String format, Object arg0, Object arg1)
		    ulong local125 = 0

		    UnityEngine.Debug.Log(local124) //(Object message)

		    INSN_180B7EDFA:
		    ulong local127 = 0

		    Unity.Entities.EntityManager local128 = .EntityManager

		    .SetComponentData<ProjectM.FadeToBlack_Manual>()

		    System.Boolean local129 = .HasComponent<ProjectM.RespawnCharacter>()

		    if (local129 == False)
                goto INSN_180B7EED0
            endif

		    ProjectM.RespawnCharacter local130 = .GetComponent<ProjectM.RespawnCharacter>(local76) //(Entity entity)
		    System.Single local131 = local130.MinTimeToRespawn
		    System.Int32 local132 = local130.FadeEntity.Version
		    ulong local133 = 0

		    .SetComponent<ProjectM.RespawnCharacter>()

		    INSN_180B7EED0:
		    ulong local135 = 0

		    Unity.Entities.EntityManager local136 = .EntityManager

		    System.Boolean local137 = .HasComponent<ProjectM.Buff>()

		    if (local137 == False)
                goto INSN_180B7EFAC
            endif
		    ulong local138 = 0
		    ulong local139 = 0

		    ProjectM.Shared.DestroyUtility.Destroy()
		    ulong local140 = 0

		    .SetComponent<ProjectM.SpawnCharacter>()

		    INSN_180B7EFAC:
		    ulong local142 = 0

		    Unity.Entities.EntityManager local143 = .EntityManager

		    System.Boolean local144 = .HasComponent<ProjectM.RespawnPoint>()

		    if (local144 == False)
                goto INSN_180B7F4ED
            endif
		    ulong local145 = 0

		    Unity.Entities.EntityManager local146 = .EntityManager

		    ProjectM.RespawnPoint local147 = .GetComponentData<ProjectM.RespawnPoint>()
		    ProjectM.PrefabGUID local149 = local147.SpawnSleepingBuff

		    if ( == 0)
                goto INSN_180B7F250
            endif

		    System.Boolean local150 = .TryGetValue(local149, local4) //(TKey key, TValue& item)

		    if (local150 == False)
                goto INSN_180B7F250
            endif
		    ulong local151 = 0

		    ProjectM.BuffUtility/GetBuffComponentsFuncs local152 = ProjectM.BuffUtility/GetBuffComponentsFuncs.Create()
		    System.Int64 local153 = 2
		    System.Int32 local154 = local152.Buff.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Nullable`1<System.Single> GetPvPProtectionDuration(ProjectM.PvPProtectionMode pvPProtectionMode)

		if (pvPProtectionMode != constant5)

		    ..ctor(pvPProtectionMode) //(T value)
		    return local2
		endif
        

		..ctor(pvPProtectionMode) //(T value)
		return local2

		..ctor(pvPProtectionMode) //(T value)
		return local2

		..ctor(pvPProtectionMode) //(T value)
		return local2

		..ctor(pvPProtectionMode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void GiveGiveRandomTier02PlusGearStartItems(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity characterEntity)
		ulong local3 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local5 = random.state
		System.String[] local6 = new System.String[8]

		if ("Item_Head_T02_BanditGear" != 0)

		    if ("Item_Head_T02_BanditGear" == 0)
                goto INSN_180B7CB44
            endif
		endif
        
		local6[0] = "Item_Head_T02_BanditGear"

		if ("Item_Head_T02_Cloth" == 0)
            goto INSN_180B7BD8C
        endif

		if ("Item_Head_T02_Cloth" == 0)
            goto INSN_180B7CB64
        endif

		INSN_180B7BD8C:
		local6[1] = "Item_Head_T02_Cloth"

		if ("Item_Head_T02_Copper" == 0)
            goto INSN_180B7BDD1
        endif

		if ("Item_Head_T02_Copper" == 0)
            goto INSN_180B7CB84
        endif

		INSN_180B7BDD1:
		local6[2] = "Item_Head_T02_Copper"

		if ("Item_Head_T03_Cotton" == 0)
            goto INSN_180B7BE16
        endif

		if ("Item_Head_T03_Cotton" == 0)
            goto INSN_180B7CBA4
        endif

		INSN_180B7BE16:
		local6[3] = "Item_Head_T03_Cotton"

		if ("Item_Head_T03_HunterRaiment" == 0)
            goto INSN_180B7BE5B
        endif

		if ("Item_Head_T03_HunterRaiment" == 0)
            goto INSN_180B7CBC4
        endif

		INSN_180B7BE5B:
		local6[4] = "Item_Head_T03_HunterRaiment"

		if ("Item_Head_T03_Iron" == 0)
            goto INSN_180B7BEA0
        endif

		if ("Item_Head_T03_Iron" == 0)
            goto INSN_180B7CBE4
        endif

		INSN_180B7BEA0:
		local6[5] = "Item_Head_T03_Iron"

		if ("Item_Head_T04_Silk" == 0)
            goto INSN_180B7BEE5
        endif

		if ("Item_Head_T04_Silk" == 0)
            goto INSN_180B7CC04
        endif

		INSN_180B7BEE5:
		local6[6] = "Item_Head_T04_Silk"

		if ("Item_Head_T04_Steel" == 0)
            goto INSN_180B7BF2A
        endif

		if ("Item_Head_T04_Steel" == 0)
            goto INSN_180B7CC24
        endif

		INSN_180B7BF2A:
		local6[7] = "Item_Head_T04_Steel"
		System.Int32 length = local6.Length
		ulong local8 = 0

		if (length == 0)
            goto INSN_180B7BFA0
        endif
		System.Int32 local9 = length - 1
		System.Int32 local10 = local9 * local5
		System.String string = local6[local10]

		this.GiveItemByNameToUser(entityManager, characterEntity, string, local11) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		INSN_180B7BFA0:
		System.String[] local13 = new System.String[8]

		if ("Item_Chest_T02_BanditGear" == 0)
            goto INSN_180B7BFE8
        endif

		if ("Item_Chest_T02_BanditGear" == 0)
            goto INSN_180B7CC54
        endif

		INSN_180B7BFE8:
		local13[0] = "Item_Chest_T02_BanditGear"

		if ("Item_Chest_T02_Cloth" == 0)
            goto INSN_180B7C02C
        endif

		if ("Item_Chest_T02_Cloth" == 0)
            goto INSN_180B7CC74
        endif

		INSN_180B7C02C:
		local13[1] = "Item_Chest_T02_Cloth"

		if ("Item_Chest_T02_Copper" == 0)
            goto INSN_180B7C071
        endif

		if ("Item_Chest_T02_Copper" == 0)
            goto INSN_180B7CC94
        endif

		INSN_180B7C071:
		local13[2] = "Item_Chest_T02_Copper"

		if ("Item_Chest_T03_Cotton" == 0)
            goto INSN_180B7C0B6
        endif

		if ("Item_Chest_T03_Cotton" == 0)
            goto INSN_180B7CCB4
        endif

		INSN_180B7C0B6:
		local13[3] = "Item_Chest_T03_Cotton"

		if ("Item_Chest_T03_HunterRaiment" == 0)
            goto INSN_180B7C0FB
        endif

		if ("Item_Chest_T03_HunterRaiment" == 0)
            goto INSN_180B7CCD4
        endif

		INSN_180B7C0FB:
		local13[4] = "Item_Chest_T03_HunterRaiment"

		if ("Item_Chest_T03_Iron" == 0)
            goto INSN_180B7C140
        endif

		if ("Item_Chest_T03_Iron" == 0)
            goto INSN_180B7CCF4
        endif

		INSN_180B7C140:
		local13[5] = "Item_Chest_T03_Iron"

		if ("Item_Chest_T04_Silk" == 0)
            goto INSN_180B7C185
        endif

		if ("Item_Chest_T04_Silk" == 0)
            goto INSN_180B7CD14
        endif

		INSN_180B7C185:
		local13[6] = "Item_Chest_T04_Silk"

		if ("Item_Chest_T04_Steel" == 0)
            goto INSN_180B7C1CA
        endif

		if ("Item_Chest_T04_Steel" == 0)
            goto INSN_180B7CD34
        endif

		INSN_180B7C1CA:
		local13[7] = "Item_Chest_T04_Steel"
		System.Int32 length2 = local13.Length

		if (length2 == 0)
            goto INSN_180B7C23C
        endif
		System.Int32 local15 = length2 - 1
		System.Int32 local16 = local15 * local5
		System.String string2 = local13[local16]

		this.GiveItemByNameToUser(entityManager, characterEntity, string2, local17) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		INSN_180B7C23C:
		System.String[] local19 = new System.String[8]

		if ("Item_Legs_T02_BanditGear" == 0)
            goto INSN_180B7C284
        endif

		if ("Item_Legs_T02_BanditGear" == 0)
            goto INSN_180B7CD64
        endif

		INSN_180B7C284:
		local19[0] = "Item_Legs_T02_BanditGear"

		if ("Item_Legs_T02_Cloth" == 0)
            goto INSN_180B7C2C8
        endif

		if ("Item_Legs_T02_Cloth" == 0)
            goto INSN_180B7CD84
        endif

		INSN_180B7C2C8:
		local19[1] = "Item_Legs_T02_Cloth"

		if ("Item_Legs_T02_Copper" == 0)
            goto INSN_180B7C30D
        endif

		if ("Item_Legs_T02_Copper" == 0)
            goto INSN_180B7CDA4
        endif

		INSN_180B7C30D:
		local19[2] = "Item_Legs_T02_Copper"

		if ("Item_Legs_T03_Cotton" == 0)
            goto INSN_180B7C352
        endif

		if ("Item_Legs_T03_Cotton" == 0)
            goto INSN_180B7CDC4
        endif

		INSN_180B7C352:
		local19[3] = "Item_Legs_T03_Cotton"

		if ("Item_Legs_T03_HunterRaiment" == 0)
            goto INSN_180B7C397
        endif

		if ("Item_Legs_T03_HunterRaiment" == 0)
            goto INSN_180B7CDE4
        endif

		INSN_180B7C397:
		local19[4] = "Item_Legs_T03_HunterRaiment"

		if ("Item_Legs_T03_Iron" == 0)
            goto INSN_180B7C3DC
        endif

		if ("Item_Legs_T03_Iron" == 0)
            goto INSN_180B7CE04
        endif

		INSN_180B7C3DC:
		local19[5] = "Item_Legs_T03_Iron"

		if ("Item_Legs_T04_Silk" == 0)
            goto INSN_180B7C421
        endif

		if ("Item_Legs_T04_Silk" == 0)
            goto INSN_180B7CE24
        endif

		INSN_180B7C421:
		local19[6] = "Item_Legs_T04_Silk"

		if ("Item_Legs_T04_Steel" == 0)
            goto INSN_180B7C466
        endif

		if ("Item_Legs_T04_Steel" == 0)
            goto INSN_180B7CE44
        endif

		INSN_180B7C466:
		local19[7] = "Item_Legs_T04_Steel"
		System.Int32 length3 = local19.Length

		if (length3 == 0)
            goto INSN_180B7C4D8
        endif
		System.Int32 local21 = length3 - 1
		System.Int32 local22 = local21 * local5
		System.String string3 = local19[local22]

		this.GiveItemByNameToUser(entityManager, characterEntity, string3, local23) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		INSN_180B7C4D8:
		System.String[] local25 = new System.String[8]

		if ("Item_Boots_T02_BanditGear" == 0)
            goto INSN_180B7C520
        endif

		if ("Item_Boots_T02_BanditGear" == 0)
            goto INSN_180B7CE74
        endif

		INSN_180B7C520:
		local25[0] = "Item_Boots_T02_BanditGear"

		if ("Item_Boots_T02_Cloth" == 0)
            goto INSN_180B7C564
        endif

		if ("Item_Boots_T02_Cloth" == 0)
            goto INSN_180B7CE94
        endif

		INSN_180B7C564:
		local25[1] = "Item_Boots_T02_Cloth"

		if ("Item_Boots_T02_Copper" == 0)
            goto INSN_180B7C5A9
        endif

		if ("Item_Boots_T02_Copper" == 0)
            goto INSN_180B7CEB4
        endif

		INSN_180B7C5A9:
		local25[2] = "Item_Boots_T02_Copper"

		if ("Item_Boots_T03_Cotton" == 0)
            goto INSN_180B7C5EE
        endif

		if ("Item_Boots_T03_Cotton" == 0)
            goto INSN_180B7CED4
        endif

		INSN_180B7C5EE:
		local25[3] = "Item_Boots_T03_Cotton"

		if ("Item_Boots_T03_HunterRaiment" == 0)
            goto INSN_180B7C633
        endif

		if ("Item_Boots_T03_HunterRaiment" == 0)
            goto INSN_180B7CEF4
        endif

		INSN_180B7C633:
		local25[4] = "Item_Boots_T03_HunterRaiment"

		if ("Item_Boots_T03_Iron" == 0)
            goto INSN_180B7C678
        endif

		if ("Item_Boots_T03_Iron" == 0)
            goto INSN_180B7CF14
        endif

		INSN_180B7C678:
		local25[5] = "Item_Boots_T03_Iron"

		if ("Item_Boots_T04_Silk" == 0)
            goto INSN_180B7C6BD
        endif

		if ("Item_Boots_T04_Silk" == 0)
            goto INSN_180B7CF34
        endif

		INSN_180B7C6BD:
		local25[6] = "Item_Boots_T04_Silk"

		if ("Item_Boots_T04_Steel" == 0)
            goto INSN_180B7C702
        endif

		if ("Item_Boots_T04_Steel" == 0)
            goto INSN_180B7CF54
        endif

		INSN_180B7C702:
		local25[7] = "Item_Boots_T04_Steel"
		System.Int32 length4 = local25.Length

		if (length4 == 0)
            goto INSN_180B7C774
        endif
		System.Int32 local27 = length4 - 1
		System.Int32 local28 = local27 * local5
		System.String string4 = local25[local28]

		this.GiveItemByNameToUser(entityManager, characterEntity, string4, local29) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		INSN_180B7C774:
		System.String[] local31 = new System.String[3]

		if ("Item_Cloak_T02_Cloth" == 0)
            goto INSN_180B7C7BC
        endif

		if ("Item_Cloak_T02_Cloth" == 0)
            goto INSN_180B7CF84
        endif

		INSN_180B7C7BC:
		local31[0] = "Item_Cloak_T02_Cloth"

		if ("Item_Cloak_T03_Cotton" == 0)
            goto INSN_180B7C800
        endif

		if ("Item_Cloak_T03_Cotton" == 0)
            goto INSN_180B7CFA4
        endif

		INSN_180B7C800:
		local31[1] = "Item_Cloak_T03_Cotton"

		if ("Item_Cloak_T04_Silk" == 0)
            goto INSN_180B7C845
        endif

		if ("Item_Cloak_T04_Silk" == 0)
            goto INSN_180B7CFC4
        endif

		INSN_180B7C845:
		local31[2] = "Item_Cloak_T04_Silk"
		System.Int32 length5 = local31.Length

		if (length5 == 0)
            goto INSN_180B7C8B7
        endif
		System.Int32 local33 = length5 - 1
		System.Int32 local34 = local33 * local5
		System.String string5 = local31[local34]

		this.GiveItemByNameToUser(entityManager, characterEntity, string5, local35) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		INSN_180B7C8B7:
		System.String[] local37 = new System.String[3]

		if ("Item_Weapon_Sword_T02_Copper" == 0)
            goto INSN_180B7C8FF
        endif

		if ("Item_Weapon_Sword_T02_Copper" == 0)
            goto INSN_180B7CFF4
        endif

		INSN_180B7C8FF:
		local37[0] = "Item_Weapon_Sword_T02_Copper"

		if ("Item_Weapon_Sword_T03_Iron" == 0)
            goto INSN_180B7C943
        endif

		if ("Item_Weapon_Sword_T03_Iron" == 0)
            goto INSN_180B7D014
        endif

		INSN_180B7C943:
		local37[1] = "Item_Weapon_Sword_T03_Iron"

		if ("Item_Weapon_Sword_T03_Steel" == 0)
            goto INSN_180B7C988
        endif

		if ("Item_Weapon_Sword_T03_Steel" == 0)
            goto INSN_180B7D034
        endif

		INSN_180B7C988:
		local37[2] = "Item_Weapon_Sword_T03_Steel"
		System.Int32 length6 = local37.Length

		if (length6 == 0)
            goto INSN_180B7C9FA
        endif
		System.Int32 local39 = length6 - 1
		System.Int32 local40 = local39 * local5
		System.String string6 = local37[local40]

		this.GiveItemByNameToUser(entityManager, characterEntity, string6, local41) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		INSN_180B7C9FA:
		System.String[] local43 = new System.String[3]

		if ("Item_Weapon_Spear_T02_Copper" == 0)
            goto INSN_180B7CA42
        endif

		if ("Item_Weapon_Spear_T02_Copper" == 0)
            goto INSN_180B7D064
        endif

		INSN_180B7CA42:
		local43[0] = "Item_Weapon_Spear_T02_Copper"

		if ("Item_Weapon_Spear_T03_Iron" == 0)
            goto INSN_180B7CA86
        endif

		if ("Item_Weapon_Spear_T03_Iron" == 0)
            goto INSN_180B7D084
        endif

		INSN_180B7CA86:
		local43[1] = "Item_Weapon_Spear_T03_Iron"

		if ("Item_Weapon_Spear_T03_Steel" == 0)
            goto INSN_180B7CACB
        endif

		if ("Item_Weapon_Spear_T03_Steel" == 0)
            goto INSN_180B7D0A4
        endif

		INSN_180B7CACB:
		local43[2] = "Item_Weapon_Spear_T03_Steel"
		System.Int32 length7 = local43.Length

		if (length7 == 0)
            goto INSN_180B7CB26
        endif
		System.Int32 local45 = length7 - 1
		System.Int32 local46 = local45 * local5
		System.String string7 = local43[local46]

		this.GiveItemByNameToUser(entityManager, characterEntity, string7, local47) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		INSN_180B7CB26:
		return
		throw new System.NullReferenceException()

		INSN_180B7CB44:

		INSN_180B7CB64:

		INSN_180B7CB84:

		INSN_180B7CBA4:

		INSN_180B7CBC4:

		INSN_180B7CBE4:

		INSN_180B7CC04:

		INSN_180B7CC24:

		INSN_180B7CC54:

		INSN_180B7CC74:

		INSN_180B7CC94:

		INSN_180B7CCB4:

		INSN_180B7CCD4:

		INSN_180B7CCF4:

		INSN_180B7CD14:

		INSN_180B7CD34:

		INSN_180B7CD64:

		INSN_180B7CD84:

		INSN_180B7CDA4:

		INSN_180B7CDC4:

		INSN_180B7CDE4:

		INSN_180B7CE04:

		INSN_180B7CE24:

		INSN_180B7CE44:

		INSN_180B7CE74:

		INSN_180B7CE94:

		INSN_180B7CEB4:

		INSN_180B7CED4:

		INSN_180B7CEF4:

		INSN_180B7CF14:

		INSN_180B7CF34:

		INSN_180B7CF54:

		INSN_180B7CF84:

		INSN_180B7CFA4:

		INSN_180B7CFC4:

		INSN_180B7CFF4:

		INSN_180B7D014:

		INSN_180B7D034:

		INSN_180B7D064:

		INSN_180B7D084:

		INSN_180B7D0A4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void GiveRandomItemByNameToUser(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity characterEntity, Unity.Mathematics.Random& random, System.String[] itemList, System.Int32 amount)

		if (constant1 != 0)

		    if ( != 0)

		        if (constant4 > 0)
		            random.state = constant6

		            this.GiveItemByNameToUser()
		        endif
                
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void GiveMidTierStartItems(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity characterEntity)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_Bone", local4) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_Plank", local5) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_CopperIngot", local6) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_AnimalHide", local7) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_Leather", local8) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_Cloth", local9) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_AetherRose", local10) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Consumable_Heart_T02_Tainted", local11) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Consumable_Heart_T01_Defiled", local12) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_Stone", local13) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_Lumber", local14) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)

		this.GiveItemByNameToUser(entityManager, characterEntity, "Item_Ingredient_Document", local15) //(EntityManager entityManager, Entity characterEntity, String itemName, Int32 amount)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void GiveItemByNameToUser(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity characterEntity, System.String itemName, System.Int32 amount)
		ulong local5 = 0

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(itemName) //(String value)

		if (isNullOrWhiteSpace == False)

		    if (constant12 > 0)

		        System.Boolean boolean = .Exists(characterEntity) //(Entity entity)

		        if (boolean == False)
                    goto INSN_180B7D329
                endif

		        Unity.Entities.World world = base.World

		        ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()

		        System.Boolean boolean2 = this.TryGetItemByName(existingSystem, itemName, local5) //(GameDataSystem gameDataSystem, String itemName, PrefabGUID& prefabGuid)

		        if (boolean2 == False)

		            System.String string = System.String.Concat("Item not found: ", itemName) //(String str0, String str1)
		        else
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = existingSystem.<ItemHashLookupMap>k__BackingField

		            System.Boolean boolean3 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		            if (local5 <= 0)
                        goto INSN_180B7D30C
                    endif

		            System.String string2 = System.String.Format("Could not give all of {0}, {1}/{2} did not fit in inventory!", itemName, local21, local21) //(String format, Object arg0, Object arg1, Object arg2)
		        endif
                

		        UnityEngine.Debug.LogWarning(string2) //(Object message)

		        INSN_180B7D30C:
		    endif
            
		    return

		    INSN_180B7D329:

		    System.String string3 = System.String.Format(" -  CharacterEntity ({0}) does not exist!", isNullOrWhiteSpace) //(String format, Object arg0)

		    System.String string4 = System.String.Concat("GiveItemByNameToUser", string3) //(String str0, String str1)

		    UnityEngine.Debug.LogWarning(string4) //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Boolean TryGetItemByName(ProjectM.GameDataSystem gameDataSystem, System.String itemName, ProjectM.PrefabGUID& prefabGuid)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = gameDataSystem.<ItemHashLookupMap>k__BackingField

		Unity.Collections.NativeHashMap`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Unity.Collections.LowLevel.Unsafe.KeyValue`2<TKey,TValue> current = .Current

		    ProjectM.PrefabGUID key = .Key
		    System.Int32 local14 = key.GuidHash

		    ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry

		    System.Boolean boolean2 = .TryGet<ProjectM.ManagedItemData>()

		    if (boolean2 != False)
		          = local5.

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)
		            prefabGuid.GuidHash = local14
		            local5 += 1
		        else
		            local5 += 1
		        endif
                

		        .Dispose()

		        if (constant31 != 0)
                    goto INSN_180B815A5
                endif

		        if (local5 == 0)
                    goto INSN_180B81592
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 114)
                    goto INSN_180B81592
                endif
		        return local6

		        INSN_180B81592:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_180B815A5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnCharacter>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant38 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant38' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()
		local14[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerTime_27 = constant46
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local17[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerRuntimeSettings_28 = constant53
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerGameBalanceSettings>()
		local20[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerGameBalanceSettings_29 = constant62
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnCharacter>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


