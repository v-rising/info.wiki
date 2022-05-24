Type: ClampRotationConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampRotationConstraint
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationData>()

		fixedChunkNativeArray..ctor()
		this.dataList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo>()

		fixedChunkNativeArray2..ctor()
		this.rootInfoList = fixedChunkNativeArray2
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray3 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray3..ctor()
		this.rootTeamList = fixedChunkNativeArray3
		MagicaCloth.FixedChunkNativeArray`1<System.Single> fixedChunkNativeArray4 = new MagicaCloth.FixedChunkNativeArray`1<System.Single>()

		fixedChunkNativeArray4..ctor()
		this.lengthBuffer = fixedChunkNativeArray4



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampRotationConstraint
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationData> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo> rootInfoList = this.rootInfoList

		rootInfoList.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		rootTeamList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<System.Single> lengthBuffer = this.lengthBuffer

		lengthBuffer.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampRotationConstraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam maxAngle, System.Single velocityInfluence, MagicaCloth.ClampRotationConstraint/ClampRotationData[] dataArray, MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo[] rootInfoArray)
		ulong local7 = 0

		if ( != 0)

		    if ( != local7)

		        if ( != 0)

		            if ( != local7)

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerTeamData team = instance.Team
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		                ulong local12 = 0

		                .Setup(maxAngle) //(BezierParam bezier)
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationData> dataList = this.dataList

		                MagicaCloth.ChunkData chunkData = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo> rootInfoList = this.rootInfoList

		                MagicaCloth.ChunkData chunkData2 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationData> dataList2 = this.dataList
		                Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ClampRotationConstraint/ClampRotationData, MagicaCloth.ClampRotationConstraint/ClampRotationData>()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo> rootInfoList2 = this.rootInfoList
		                Unity.Collections.NativeArray`1<T> nativeArray02 = rootInfoList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo, MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo>()
		                MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData> groupList = this.groupList

		                System.Int32 int32 = groupList.Add()
		                MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		                MagicaCloth.ChunkData chunkData3 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList2 = this.rootTeamList

		                rootTeamList2.Fill()
		                MagicaCloth.FixedChunkNativeArray`1<System.Single> lengthBuffer = this.lengthBuffer

		                MagicaCloth.ChunkData chunkData4 = .AddChunk()
		            else
		            endif
                    
		            return -1
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampRotationConstraint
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData> groupList = this.groupList

		MagicaCloth.MagicaPhysicsManager item2 = instance.Item
		System.IntPtr m_CachedPtr3 = item2.m_CachedPtr
		MagicaCloth.PhysicsManagerTeamData team2 = item2.team
		MagicaCloth.PhysicsManagerParticleData particle3 = item2.particle
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationData> dataList = this.dataList

		dataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo> rootInfoList = this.rootInfoList

		rootInfoList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		rootTeamList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<System.Single> lengthBuffer = this.lengthBuffer

		lengthBuffer.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampRotationConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam maxAngle, System.Single velocityInfluence)
		ulong local5 = 0

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.MagicaPhysicsManager item = instance.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr
		instance. = constant13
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
		instance. = constant14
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		  = .

		.Setup(maxAngle) //(BezierParam bezier)
		MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampRotationConstraint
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
		      = count.
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team = .Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle.flagList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = flagList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = particle2.depthList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = depthList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle3.frictionList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = frictionList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle4.InNextPosList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = inNextPosList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = particle4.Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> inNextRotList = particle5.InNextRotList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = inNextRotList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle6 = particle5.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle6.posList
		    Unity.Collections.NativeArray`1<T> nativeArray07 = posList.nativeArray0
		      = runCount.
		    Unity.Collections.NativeArray`1<T> nativeArray08 = posList.nativeArray0
		      = runCount.

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.ClampRotationConstraint/ClampRotationJob>()
		    this. = constant53
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClampRotationConstraint
	System.Void .ctor()

		base..ctor()
		return


