Type: VolumeConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.VolumeConstraint
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.VolumeConstraint/VolumeData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.VolumeConstraint/VolumeData>()

		fixedChunkNativeArray..ctor()
		this.dataList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<System.Int16> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<System.Int16>()

		fixedChunkNativeArray2..ctor()
		this.groupIndexList = fixedChunkNativeArray2
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> fixedChunkNativeArray3 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>()

		fixedChunkNativeArray3..ctor()
		this.refDataList = fixedChunkNativeArray3
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray4 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray4..ctor()
		this.writeBuffer = fixedChunkNativeArray4
		MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VolumeConstraint
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.VolumeConstraint/VolumeData> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<System.Int16> groupIndexList = this.groupIndexList

		groupIndexList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> writeBuffer = this.writeBuffer

		writeBuffer.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VolumeConstraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam stretchStiffness, MagicaCloth.BezierParam shearStiffness, MagicaCloth.VolumeConstraint/VolumeData[] dataArray, MagicaCloth.ReferenceDataIndex[] refDataArray, System.Int32 writeBufferCount)
		System.Int32 104 = 104

		if ( != 0)

		    if ( != 0)

		        if ( != 0)

		            if ( != 0)

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerTeamData team = instance.Team
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		                System.Int32 96 = 96

		                .Setup(stretchStiffness) //(BezierParam bezier)

		                .Setup(stretchStiffness) //(BezierParam bezier)
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.VolumeConstraint/VolumeData> dataList = this.dataList

		                MagicaCloth.ChunkData chunkData = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<System.Int16> groupIndexList = this.groupIndexList

		                MagicaCloth.ChunkData chunkData2 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		                MagicaCloth.ChunkData chunkData3 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> writeBuffer = this.writeBuffer

		                MagicaCloth.ChunkData chunkData4 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.VolumeConstraint/VolumeData> dataList2 = this.dataList
		                Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.VolumeConstraint/VolumeData, MagicaCloth.VolumeConstraint/VolumeData>()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList2 = this.refDataList
		                Unity.Collections.NativeArray`1<T> nativeArray02 = refDataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ReferenceDataIndex, MagicaCloth.ReferenceDataIndex>()
		                MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData> groupList = this.groupList

		                System.Int32 int32 = groupList.Add()
		                MagicaCloth.FixedChunkNativeArray`1<System.Int16> groupIndexList2 = this.groupIndexList

		                groupIndexList2.Fill()
		            else
		            endif
                    
		            return -1
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VolumeConstraint
	System.Void RemoveTeam(System.Int32 teamId)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.MagicaPhysicsManager item = instance.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr
		instance. = constant17
		MagicaCloth.PhysicsManagerParticleData particle = item.particle
		instance. = m_CachedPtr
		MagicaCloth.PhysicsManagerMeshData mesh = item.mesh
		instance. = particle
		MagicaCloth.PhysicsManagerWindData wind = item.wind
		instance. = mesh
		MagicaCloth.PhysicsManagerCompute compute = item.compute
		instance. = wind
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = item.OnPostUpdate
		instance. = compute
		instance. = onPostUpdate
		  = item.
		instance. = onPostUpdate
		System.IntPtr m_CachedPtr2 = item.m_CachedPtr
		instance. = constant18
		MagicaCloth.PhysicsManagerParticleData particle2 = item.particle
		instance.m_CachedPtr = m_CachedPtr2
		MagicaCloth.PhysicsManagerMeshData mesh2 = item.mesh
		instance.particle = particle2
		MagicaCloth.PhysicsManagerWindData wind2 = item.wind
		instance.mesh = mesh2
		MagicaCloth.PhysicsManagerCompute compute2 = item.compute
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate2 = item.OnPostUpdate
		instance.wind = wind2
		instance.compute = compute2
		instance.OnPostUpdate = onPostUpdate2
		MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData> groupList = this.groupList

		MagicaCloth.MagicaPhysicsManager item2 = instance.Item
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.VolumeConstraint/VolumeData> dataList = this.dataList
		MagicaCloth.PhysicsManagerMeshData mesh3 = item2.mesh
		MagicaCloth.PhysicsManagerWindData wind3 = item2.wind
		MagicaCloth.PhysicsManagerParticleData particle3 = item2.particle

		dataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> writeBuffer = this.writeBuffer

		writeBuffer.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<System.Int16> groupIndexList = this.groupIndexList

		groupIndexList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VolumeConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam stretchStiffness, MagicaCloth.BezierParam shearStiffness)
		System.Int32 104 = 104

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.MagicaPhysicsManager item = instance.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr
		instance. = constant15
		MagicaCloth.PhysicsManagerParticleData particle = item.particle
		instance. = m_CachedPtr
		MagicaCloth.PhysicsManagerMeshData mesh = item.mesh
		instance. = particle
		MagicaCloth.PhysicsManagerWindData wind = item.wind
		instance. = mesh
		MagicaCloth.PhysicsManagerCompute compute = item.compute
		instance. = wind
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = item.OnPostUpdate
		instance. = compute
		instance. = onPostUpdate
		  = item.
		instance. = onPostUpdate
		System.IntPtr m_CachedPtr2 = item.m_CachedPtr
		instance. = constant16
		MagicaCloth.PhysicsManagerParticleData particle2 = item.particle
		instance.m_CachedPtr = m_CachedPtr2
		MagicaCloth.PhysicsManagerMeshData mesh2 = item.mesh
		instance.particle = particle2
		MagicaCloth.PhysicsManagerWindData wind2 = item.wind
		instance.mesh = mesh2
		MagicaCloth.PhysicsManagerCompute compute2 = item.compute
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate2 = item.OnPostUpdate
		instance.wind = wind2
		instance.compute = compute2
		instance.OnPostUpdate = onPostUpdate2
		MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData> groupList = this.groupList

		MagicaCloth.MagicaPhysicsManager item2 = instance.Item
		System.IntPtr m_CachedPtr3 = item2.m_CachedPtr
		MagicaCloth.PhysicsManagerParticleData particle3 = item2.particle
		MagicaCloth.PhysicsManagerMeshData mesh3 = item2.mesh
		MagicaCloth.PhysicsManagerWindData wind3 = item2.wind
		MagicaCloth.PhysicsManagerCompute compute3 = item2.compute

		.Setup(stretchStiffness) //(BezierParam bezier)
		ulong local32 = 0

		.Setup(stretchStiffness) //(BezierParam bezier)
		MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData> groupList2 = this.groupList

		groupList2.set_Item(teamId, local32) //(Int32 index, T value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VolumeConstraint
	System.Int32 GetIterationCount()
		System.Int32 iteration = this.iteration
		return iteration



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VolumeConstraint
	Unity.Jobs.JobHandle SolverConstraint(System.Int32 runCount, System.Single dtime, System.Single updatePower, System.Int32 iteration, Unity.Jobs.JobHandle jobHandle)
		  = runCount.

		System.Int32 count = .Count

		if (count != 0)
		      = runCount.
		      = count.
		      = runCount.
		      = count.
		      = runCount.
		      = count.
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team = .Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle.InNextPosList
		      = runCount.
		    Unity.Collections.NativeArray`1<T> nativeArray0 = inNextPosList.nativeArray0
		      = runCount.

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.VolumeConstraint/VolumeCalcJob>()
		    ulong local21 = 0
		      = runCount.
		      = local21.
		      = runCount.
		      = local21.
		      = runCount.
		      = local21.
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team2 = particle.Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = team2.teamDataList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = teamDataList2.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle2 = particle.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = particle2.teamIdList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = particle.Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle3.flagList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = particle.Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList2 = particle4.InNextPosList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = inNextPosList2.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = particle4.Particle

		    System.Int32 length = particle5.Length

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.VolumeConstraint/VolumeSumJob>()
		    this. = constant57
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VolumeConstraint
	System.Void .ctor()

		base..ctor()
		return


