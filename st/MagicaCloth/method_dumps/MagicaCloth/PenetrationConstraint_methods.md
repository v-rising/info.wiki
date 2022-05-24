Type: PenetrationConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint
	System.Void Create()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PenetrationConstraint/PenetrationData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PenetrationConstraint/PenetrationData>()

		fixedChunkNativeArray..ctor()
		this.dataList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>()

		fixedChunkNativeArray2..ctor()
		this.refDataList = fixedChunkNativeArray2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint
	System.Void Release()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PenetrationConstraint/PenetrationData> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, MagicaCloth.ClothParams/PenetrationMode mode, MagicaCloth.BezierParam distance, MagicaCloth.BezierParam radius, MagicaCloth.PenetrationConstraint/PenetrationData[] moveLimitDataList, MagicaCloth.ReferenceDataIndex[] refDataArray)
		System.Int32 local8 = mode.value__
		ulong local9 = 0

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.MagicaPhysicsManager item = instance.Item
		ulong local15 = 0

		.Setup()

		.Setup()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PenetrationConstraint/PenetrationData> dataList = this.dataList
		  = local8.

		MagicaCloth.ChunkData chunkData = .AddChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList
		  = teamId.

		MagicaCloth.ChunkData chunkData2 = .AddChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PenetrationConstraint/PenetrationData> dataList2 = this.dataList
		Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.PenetrationConstraint/PenetrationData, MagicaCloth.PenetrationConstraint/PenetrationData>()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList2 = this.refDataList
		Unity.Collections.NativeArray`1<T> nativeArray02 = refDataList2.nativeArray0
		local8 = teamId

		MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ReferenceDataIndex, MagicaCloth.ReferenceDataIndex>()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData> groupList = this.groupList

		System.Int32 int32 = groupList.Add()
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint
	System.Void RemoveTeam(System.Int32 teamId)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PenetrationConstraint/PenetrationData> dataList = this.dataList
		  = .
		  = .

		dataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam distance, MagicaCloth.BezierParam radius)
		MagicaCloth.MagicaPhysicsManager Manager = this.<Manager>k__BackingField
		ulong local6 = 0

		MagicaCloth.PhysicsManagerTeamData team = Manager.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.MagicaPhysicsManager item = Manager.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr
		Manager. = constant11
		MagicaCloth.PhysicsManagerParticleData particle = item.particle
		Manager. = m_CachedPtr
		MagicaCloth.PhysicsManagerMeshData mesh = item.mesh
		Manager. = particle
		MagicaCloth.PhysicsManagerWindData wind = item.wind
		Manager. = mesh
		MagicaCloth.PhysicsManagerCompute compute = item.compute
		Manager. = wind
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = item.OnPostUpdate
		Manager. = compute
		Manager. = onPostUpdate
		  = item.
		Manager. = onPostUpdate
		System.IntPtr m_CachedPtr2 = item.m_CachedPtr
		Manager. = constant12
		MagicaCloth.PhysicsManagerParticleData particle2 = item.particle
		Manager.m_CachedPtr = m_CachedPtr2
		MagicaCloth.PhysicsManagerMeshData mesh2 = item.mesh
		Manager.particle = particle2
		MagicaCloth.PhysicsManagerWindData wind2 = item.wind
		Manager.mesh = mesh2
		MagicaCloth.PhysicsManagerCompute compute2 = item.compute
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate2 = item.OnPostUpdate
		Manager.wind = wind2
		Manager.compute = compute2
		Manager.OnPostUpdate = onPostUpdate2
		MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .

		.Setup(distance) //(BezierParam bezier)

		.Setup(distance) //(BezierParam bezier)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint
	Unity.Jobs.JobHandle SolverConstraint(System.Int32 runCount, System.Single dtime, System.Single updatePower, System.Int32 iteration, Unity.Jobs.JobHandle jobHandle)
		  = runCount.

		System.Int32 count = .Count

		if (count != 0)
		    ulong local7 = 0
		      = runCount.
		      = local7.
		      = runCount.
		      = local7.
		      = runCount.
		      = local7.
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle.flagList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = flagList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = particle2.teamIdList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle

		    if (particle3.nextPosSwitch == 0)
		    else
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos1List = particle3.nextPos1List
		    endif
            
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = nextPos1List.Particle

		    if (particle4.nextRotSwitch != 0)
                goto INSN_181BF9830
            endif

		    INSN_181BF9830:
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> nextRot1List = particle4.nextRot1List
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = nextRot1List.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = particle5.transformIndexList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle6 = nextRot1List.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = particle6.depthList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle7 = nextRot1List.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = particle7.basePosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle8 = nextRot1List.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = particle8.baseRotList
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team = nextRot1List.Team
		    MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = team.colliderList
		      = runCount.

		    MagicaCloth.PhysicsManagerBoneData bone = nextRot1List.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = bone.boneSclList
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team2 = nextRot1List.Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team2.teamDataList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle9 = nextRot1List.Particle

		    if (particle9.nextPosSwitch != 0)
                goto INSN_181BF99D8
            endif

		    INSN_181BF99D8:
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> nextPos0List = particle9.nextPos0List
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle10 = nextPos0List.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle10.posList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle11 = nextPos0List.Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = particle11.flagList

		    if (flagList2 == 0)
                goto INSN_181BF9A6D
            endif

		    INSN_181BF9A6D:

		    if (flagList2 != 0)
                goto INSN_181BF9AA0
            endif

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.PenetrationConstraint/PenetrationJob>()
		      = runCount.
		    particle11. = constant75

		    MagicaCloth.PhysicsManagerParticleData particle12 = .Particle
		    System.Int32 nextPosSwitch = particle12.nextPosSwitch
		    nextPosSwitch += 1

		    if (particle12 >= 0)
                goto INSN_181BF9B4B
            endif
		    nextPosSwitch += 1

		    INSN_181BF9B4B:
		    particle12.nextPosSwitch = nextPosSwitch
		    this. = constant78
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PenetrationConstraint
	System.Void .ctor()
		this.iteration = 1

		base..ctor()
		return


