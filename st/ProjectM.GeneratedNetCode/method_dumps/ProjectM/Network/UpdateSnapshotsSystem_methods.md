Type: UpdateSnapshotsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void ValidateEstimatedSize(System.Int32 estimatedSize)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void OnCreate()
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[0]
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkId>()
		local3[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.FrameChanged>()
		local3[1] = componentType2
		System.Int32 16 = 16

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(16, local3) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_180478226
            endif
		endif
        
		local2[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._Query = constant32
		System.Int32 4 = 4

		..ctor(1000, 4) //(Int32 initialCapacity, Allocator allocator)
		this._ComponentCommandBuffer = constant32
		System.Int32 4 = 4

		..ctor(1000, 4) //(Int32 initialCapacity, Allocator allocator)
		this._ChunkCommandBuffer = constant32

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.SharedComponentAccessManager`1<ProjectM.Network.NetworkSnapshotType> sharedComponentAccessManager = new ProjectM.SharedComponentAccessManager`1<ProjectM.Network.NetworkSnapshotType>()

		sharedComponentAccessManager..ctor(entityManager) //(EntityManager entityManager)
		this._NetworkSnapshotTypeLookup = sharedComponentAccessManager

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		ulong local17 = 0
		this._WorldFrame = constant42

		local17..ctor()

		local17..ctor()

		this.GetAllNetworkedComponents()

		Unity.Collections.NativeArray`1<T> nativeArray = this.AsArray()
		ulong local20 = 0
		System.Int32 4 = 4

		this..ctor()
		this._NetworkedComponents = constant47

		this.RegisterReadWriteDependencies()

		this.ValidateAllNetworkedComponents()
		return
		throw new System.NullReferenceException()

		INSN_180478226:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void OnDestroy()
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()
		ProjectM.SharedComponentAccessManager`1<ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypeLookup = this._NetworkSnapshotTypeLookup

		_NetworkSnapshotTypeLookup.Dispose()

		.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void OnUpdate()
		ulong local1 = 0

		.Clear()

		.Clear()
		ProjectM.SharedComponentAccessManager`1<ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypeLookup = this._NetworkSnapshotTypeLookup

		_NetworkSnapshotTypeLookup.Update(True) //(Boolean updateSharedComponentCollection)
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArray()

		..ctor(3) //(Allocator allocator)

		System.UInt32 lastSystemVersion = base.LastSystemVersion
		ProjectM.SharedComponentAccessManager`1<ProjectM.Network.NetworkSnapshotType> _NetworkSnapshotTypeLookup2 = this._NetworkSnapshotTypeLookup

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.SharedComponentAccessor`1<T> accessor = .GetAccessor()

		Unity.Collections.NativeQueue`1/ParallelWriter<T> parallelWriter = .AsParallelWriter()

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobForExtensions.ScheduleParallel<ProjectM.Network.UpdateSnapshotsSystem/CreateComponentCommandsJob>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Network.UpdateSnapshotsSystem/CreateChunkCommandsJob>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = .Dispose()

		Unity.Jobs.JobHandle dependency4 = .Dependency

		Unity.Jobs.JobHandle jobHandle4 = .Dispose()
		Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/ChunkCommand> _ChunkCommandBuffer = this._ChunkCommandBuffer

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.NetSnapshot>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.SnapshotFrameChangedBuffer> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Network.SnapshotFrameChangedBuffer>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.FrameChanged> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Network.FrameChanged>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Network.UpToDateUserBitMask>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		ProjectM.WorldFrame singleton = .GetSingleton()

		System.UInt32 globalSystemVersion = base.GlobalSystemVersion

		Unity.Jobs.JobHandle dependency5 = .Dependency

		Unity.Jobs.JobHandle jobHandle5 = Unity.Jobs.IJobForExtensions.ScheduleParallel<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob>()

		base.set_Dependency()

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LogPrioritization>()

		if (boolean != False)

		    this.LogChunkCommands()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	static System.Int32 GetChunkCount(Unity.Collections.NativeArray`1<ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand> componentCommandArray, System.Int32 chunkIndex, System.Int32 currentIndex)
		System.Int32 m_Length = componentCommandArray.m_Length
		currentIndex += 1

		if (currentIndex < m_Length)
		    chunkIndex = currentIndex

		    ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Network.UpdateSnapshotsSystem/ComponentCommand>()

		    if (chunkIndex == constant8)
		         += 1
		        currentIndex += 1
		    endif
            
		    return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void GetAllNetworkedComponents(Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInfo> networkedComponents)

		networkedComponents.ResizeUninitialized(198) //(Int32 length)
		ulong local2 = 0
		ulong local3 = 0

		networkedComponents.set_Item(local3, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		System.Int32 1 = 1

		networkedComponents.set_Item(1, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		System.Int32 2 = 2

		networkedComponents.set_Item(2, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.YieldResourcesOnSalvage>()
		System.Int32 3 = 3

		networkedComponents.set_Item(3, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Vision>()
		System.Int32 4 = 4

		networkedComponents.set_Item(4, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Velocity>()
		System.Int32 5 = 5

		networkedComponents.set_Item(5, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.VBloodConsumeSource>()
		System.Int32 6 = 6

		networkedComponents.set_Item(6, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.VBloodBoundMapIcon>()
		System.Int32 7 = 7

		networkedComponents.set_Item(7, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<ProjectM.VBloodAbilityReplaceBuff>()
		System.Int32 8 = 8

		networkedComponents.set_Item(8, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WaypointMapIcon>()
		System.Int32 9 = 9

		networkedComponents.set_Item(9, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_TwoSplits>()
		System.Int32 10 = 10

		networkedComponents.set_Item(10, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_NotSplit>()
		System.Int32 11 = 11

		networkedComponents.set_Item(11, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_FourSplits>()
		System.Int32 12 = 12

		networkedComponents.set_Item(12, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UserTeam>()
		System.Int32 13 = 13

		networkedComponents.set_Item(13, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UserOwner>()
		System.Int32 14 = 14

		networkedComponents.set_Item(14, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UserMapZoneElement>()

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.Snapshot_UserMapZoneElement>()
		System.Int32 15 = 15

		networkedComponents.set_Item(15, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UserHealth>()
		System.Int32 16 = 16

		networkedComponents.set_Item(16, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnlockedVBlood>()

		Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.Snapshot_UnlockedVBlood>()
		System.Int32 17 = 17

		networkedComponents.set_Item(17, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType20 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnlockedWaypointElement>()

		Unity.Entities.ComponentType componentType21 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.Snapshot_UnlockedWaypointElement>()
		System.Int32 18 = 18

		networkedComponents.set_Item(18, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType22 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitStats>()
		System.Int32 19 = 19

		networkedComponents.set_Item(19, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType23 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitSpawnHandler>()
		System.Int32 20 = 20

		networkedComponents.set_Item(20, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType24 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitSpawnerstation>()
		System.Int32 21 = 21

		networkedComponents.set_Item(21, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType25 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UnitLevel>()
		System.Int32 22 = 22

		networkedComponents.set_Item(22, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType26 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TravelToTargetRadius>()
		System.Int32 23 = 23

		networkedComponents.set_Item(23, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType27 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TravelToTarget>()
		System.Int32 24 = 24

		networkedComponents.set_Item(24, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType28 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TravelBuff>()
		System.Int32 25 = 25

		networkedComponents.set_Item(25, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType29 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Torture>()
		System.Int32 26 = 26

		networkedComponents.set_Item(26, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType30 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TimeScale>()
		System.Int32 27 = 27

		networkedComponents.set_Item(27, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType31 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Tiles.TileModel>()
		System.Int32 28 = 28

		networkedComponents.set_Item(28, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType32 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TeleportBuff>()
		System.Int32 29 = 29

		networkedComponents.set_Item(29, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType33 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TeamAllies>()

		Unity.Entities.ComponentType componentType34 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.Snapshot_TeamAllies>()
		System.Int32 30 = 30

		networkedComponents.set_Item(30, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType35 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Team>()
		System.Int32 31 = 31

		networkedComponents.set_Item(31, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType36 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TargetDirection>()
		System.Int32 32 = 32

		networkedComponents.set_Item(32, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType37 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TargetAoE>()
		System.Int32 33 = 33

		networkedComponents.set_Item(33, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType38 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TakeDamageInSun>()
		System.Int32 34 = 34

		networkedComponents.set_Item(34, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType39 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SyncedServerDebugSettings>()
		System.Int32 35 = 35

		networkedComponents.set_Item(35, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType40 = Unity.Entities.ComponentType.ReadWrite<ProjectM.StoredBlood>()
		System.Int32 36 = 36

		networkedComponents.set_Item(36, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType41 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Stealthable>()
		System.Int32 37 = 37

		networkedComponents.set_Item(37, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType42 = Unity.Entities.ComponentType.ReadWrite<ProjectM.StationServants>()
		System.Int32 38 = 38

		networkedComponents.set_Item(38, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType43 = Unity.Entities.ComponentType.ReadWrite<ProjectM.StaticTransformCompatible>()
		System.Int32 39 = 39

		networkedComponents.set_Item(39, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType44 = Unity.Entities.ComponentType.ReadWrite<ProjectM.StartGraveyardMapIcon>()
		System.Int32 40 = 40

		networkedComponents.set_Item(40, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType45 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpellTarget>()
		System.Int32 41 = 41

		networkedComponents.set_Item(41, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType46 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpellMovement>()
		System.Int32 42 = 42

		networkedComponents.set_Item(42, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType47 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnSleepingBuff>()
		System.Int32 43 = 43

		networkedComponents.set_Item(43, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType48 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnedUnitsBuffer>()

		Unity.Entities.ComponentType componentType49 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>()
		System.Int32 44 = 44

		networkedComponents.set_Item(44, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType50 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Shared.Durability>()
		System.Int32 45 = 45

		networkedComponents.set_Item(45, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType51 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Shapeshift>()
		System.Int32 46 = 46

		networkedComponents.set_Item(46, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType52 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerTime>()
		System.Int32 47 = 47

		networkedComponents.set_Item(47, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType53 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerDebugViewData>()
		System.Int32 48 = 48

		networkedComponents.set_Item(48, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType54 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerDebugLogs>()
		System.Int32 49 = 49

		networkedComponents.set_Item(49, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType55 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServantPower>()
		System.Int32 50 = 50

		networkedComponents.set_Item(50, local2) //(Int32 index, T value)

		Unity.Entities.ComponentType componentType56 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServantEquipment>()
		System.Int32 51 = 51

		networkedComponents.set_Item(51, local2) //(Int32 index, T value)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void RegisterReadWriteDependencies()

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType2) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.YieldResourcesOnSalvage>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType3) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Vision>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType4) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Velocity>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType5) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodConsumeSource>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType6) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodBoundMapIcon>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType7) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodAbilityReplaceBuff>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType8) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.WaypointMapIcon>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType9) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Wallpaper_TwoSplits>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType10) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Wallpaper_NotSplit>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType11) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Wallpaper_FourSplits>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType12) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserTeam>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType13) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserOwner>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType14) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserMapZoneElement>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType15) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserHealth>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType16) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnlockedVBlood>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType17) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnlockedWaypointElement>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType18) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitStats>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType19) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType20 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitSpawnHandler>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType20) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType21 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitSpawnerstation>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType21) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType22 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UnitLevel>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType22) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType23 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TravelToTargetRadius>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType23) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType24 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TravelToTarget>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType24) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType25 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TravelBuff>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType25) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType26 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Torture>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType26) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType27 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TimeScale>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType27) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType28 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.TileModel>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType28) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType29 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportBuff>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType29) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType30 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeamAllies>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType30) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType31 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType31) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType32 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TargetDirection>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType32) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType33 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TargetAoE>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType33) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType34 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TakeDamageInSun>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType34) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType35 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SyncedServerDebugSettings>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType35) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType36 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StoredBlood>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType36) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType37 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Stealthable>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType37) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType38 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StationServants>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType38) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType39 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticTransformCompatible>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType39) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType40 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StartGraveyardMapIcon>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType40) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType41 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType41) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType42 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellMovement>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType42) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType43 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnSleepingBuff>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType43) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType44 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnedUnitsBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType44) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType45 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Shared.Durability>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType45) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType46 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Shapeshift>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType46) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType47 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerTime>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType47) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType48 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerDebugViewData>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType48) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType49 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerDebugLogs>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType49) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType50 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantPower>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType50) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType51 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantEquipment>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType51) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType52 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantConnectedCoffin>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType52) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType53 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServantCoffinstation>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType53) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType54 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.SpawnSequenceForEntity>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType54) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType55 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ScrollingCombatTextMessage>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType55) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType56 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType56) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType57 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Salvagestation>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType57) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType58 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Restricted_InventoryBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType58) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType59 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RespawnPointOwnerBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType59) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType60 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RespawnPointOwner>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType60) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType61 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RespawnPoint>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType61) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType62 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RespawnCharacter>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType62) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType63 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ResearchBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType63) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType64 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RefinementstationRecipesBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType64) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType65 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Refinementstation>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType65) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType66 = Unity.Entities.ComponentType.ReadOnly<ProjectM.QueuedWorkstationCraftAction>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType66) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType67 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PylonstationUpgradesBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType67) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType68 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PylonstationCastleDestroyBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType68) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType69 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PylonstationCastleClaimBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType69) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType70 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Pylonstation>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType70) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType71 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProjectileDestroyData>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType71) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType72 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressionMapper>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType72) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType73 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressionBookTechElement>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType73) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType74 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressionBookShapeshiftElement>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType74) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType75 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressionBookRecipeElement>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType75) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType76 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressionBookBlueprintElement>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType76) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType77 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Prisonstation>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType77) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType78 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrisonCell>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType78) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType79 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlayerMapIcon>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType79) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType80 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlayerCharacter>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType80) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType81 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlaceTilemodelAbility>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType81) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType82 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PlacementDestroyData>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType82) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType83 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PerksBuffer>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType83) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType84 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PavementBonusSource>()

		UnsafeChunkUtility.AddReaderWriter(this, componentType84) //(SystemBase system, ComponentType componentType)

		Unity.Entities.ComponentType componentType85 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PavementBonus>()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void ValidateAllNetworkedComponents()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	static System.Void GetComponentsForNetworkArchetype(ProjectM.Network.NetworkSnapshotType networkArchetype, Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/GeneratedNetworkedComponent> networkedComponents)
		ulong local2 = 0

		if ( <= 251)
		    local6 += constant11
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	static System.Void GetNetworkedComponentsForArchetype(Unity.Entities.ArchetypeChunk& chunk, Unity.Collections.NativeArray`1<ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInfo>& networkedComponents, Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/GeneratedNetworkedComponent>& generatedNetworkedComponents, Unity.Collections.NativeList`1<ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInSnapshot>& networkedComponentsInSnapshots, ProjectM.Network.NetworkSnapshotType networkSnapshotType)

		networkedComponentsInSnapshots.Clear()
		ulong local6 = 0

		System.Int32 length = generatedNetworkedComponents.Length

		if (length > 0)

		    T item = generatedNetworkedComponents.Item
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Int32 indexInTypeArray = UnsafeChunkUtility.GetIndexInTypeArray()

		    if (indexInTypeArray != 0xFFFF)

		        if (constant17 != 0)

		            System.Int32 indexInTypeArray2 = UnsafeChunkUtility.GetIndexInTypeArray()

		            if (indexInTypeArray2 == 0xFFFF)
                        goto INSN_180477059
                    endif
		        endif
                

		        networkedComponentsInSnapshots.Add()

		        INSN_180477059:

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)
		    else

		        System.String string2 = System.String.Format("typeIndexInArchetype was -1 for NetworkComponentIndex: {0}. networkSnapshotType: {1}", indexInTypeArray, indexInTypeArray) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string2) //(Object message)
		    endif
            
		    local6 += 1

		    System.Int32 length2 = generatedNetworkedComponents.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void LogChunkCommands()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Jobs.JobHandle dependency = .Dependency

		.Complete()
		System.Int32 1 = 1
		System.Int32 2 = 2
		System.Int32 m_Length = this._NetworkedComponents.m_Length

		..ctor(m_Length, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		System.Int32 1 = 1
		System.Int32 2 = 2
		System.Int32 m_Length2 = this._NetworkedComponents.m_Length

		..ctor(m_Length2, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		System.Int64 local12 = 0xFFFF
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    if (item > 0)
		        local18 += local3

		        T item2 = .Item
		          = .

		        System.Int32 chunkEntityCount = .ChunkEntityCount
		        local3 += 1
		    endif
            
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("UpdateSnapshotSystem") //(String value)

		..ctor()

		if (local2 <= 0)
            goto INSN_1804776CA
        endif

		if (constant65 <= 0)
            goto INSN_1804776BC
        endif
		ulong local28 = 0
		Unity.Collections.NativeArray`1<ProjectM.Network.UpdateSnapshotsSystem/NetworkedComponentInfo> _NetworkedComponents = this._NetworkedComponents

		.Add()

		INSN_1804776BC:
		local3 += 1
		local3 += 8
		local3 += 4

		INSN_1804776CA:

		Unity.Collections.NativeSortExtension.Sort<ProjectM.Network.UpdateSnapshotsSystem/ComponentLogging>(local2) //(NativeList`1 list)

		System.Int32 length3 = .Length

		System.String string = System.String.Format("Components Dirtied: {0}", length3) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string) //(String value)

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_180477848
        endif

		T current = .Current
		  = .

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex()

		System.String string2 = System.String.Format("Entities: {0} Chunks: {1} Component: {2}", local41, local41, local41) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string2) //(String value)

		INSN_180477848:
		ulong local47 = 0

		.Dispose()

		if (componentType != 0)
            goto INSN_180477EBB
        endif

		Unity.Entities.EntityTypeHandle entityTypeHandle = .GetEntityTypeHandle()
		System.Int32 local50 = entityTypeHandle.m_Length

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine()

		System.Int32 length4 = local3.Length

		System.Int32 length5 = .Length

		System.String string3 = System.String.Format("Chunks commands: {0} component commands: {1}", length4, length5) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string3) //(String value)

		System.Int32 length6 = local3.Length

		if (length6 <= 0)
            goto INSN_180477C74
        endif

		T item3 = .Item
		  = .
		  = .
		  = .
		  = .

		if (item3 <= 0)
            goto INSN_180477C53
        endif

		[instruction error - managed method being called is null]

		if (item3 == 0)
            goto INSN_180477A8B
        endif

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine()

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		System.String string4 = System.String.Format("{0}      NetworkArchetype: {1}", debugName, debugName) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine(string4) //(String value)

		INSN_180477A8B:
		local62 += local47

		T item4 = .Item
		  = .
		System.Int64 local78 = 4
		System.Object[] local79 = new System.Object[4]
		local79[0] = local80

		System.Type type = Unity.Entities.TypeManager.GetType(local47) //(Int32 typeIndex)
		local79[1] = type

		System.Int32 chunkEntityCount2 = .ChunkEntityCount
		local79[2] = chunkEntityCount2

		System.Int32 capacity = .Capacity
		chunkEntityCount2 = capacity
		local79[3] = chunkEntityCount2
		capacity = chunkEntityCount2

		System.String string5 = System.String.Format("ChunkIndex: {0} Component: {1} entities: {2} / {3}", local79) //(String format, Object[] args)

		System.Text.StringBuilder stringBuilder9 = stringBuilder.AppendLine(string5) //(String value)
		local47 += 1
		ulong local91 = 0

		INSN_180477C53:
		local47 += 1

		System.Int32 length7 = local47.Length

		INSN_180477C74:

		System.Text.StringBuilder stringBuilder10 = stringBuilder.AppendLine()

		System.Text.StringBuilder stringBuilder11 = stringBuilder.AppendLine("Chunk entities") //(String value)

		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Network.NetSnapshot>()

		System.Int32 length8 = local47.Length

		if (length8 <= 0)
            goto INSN_180477E5C
        endif

		T item5 = .Item
		  = .
		  = .

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .GetNativeArray()

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		System.Int32 count = .Count

		if (count <= 0)
            goto INSN_180477E3C
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName()

		System.String string6 = System.String.Format("{0}:{1} - {2}", count, count, debugName2) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder12 = stringBuilder.AppendLine(string6) //(String value)
		local91 += 1

		System.Int32 count2 = .Count

		INSN_180477E3C:
		local91 += 1

		System.Int32 length9 = local3.Length

		INSN_180477E5C:

		System.String string7 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string7) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_180477EBB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


