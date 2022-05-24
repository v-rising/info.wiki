Type: RestoreRotationConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreRotationConstraint
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreRotationConstraint/RotationData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreRotationConstraint/RotationData>()

		fixedChunkNativeArray..ctor()
		this.dataList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>()

		fixedChunkNativeArray2..ctor()
		this.refDataList = fixedChunkNativeArray2
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreRotationConstraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreRotationConstraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreRotationConstraint
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreRotationConstraint/RotationData> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreRotationConstraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreRotationConstraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam power, System.Single velocityInfluence, MagicaCloth.RestoreRotationConstraint/RotationData[] dataArray, MagicaCloth.ReferenceDataIndex[] refDataArray)
		ulong local7 = 0

		if ( != 0)

		    if ( != local7)

		        if ( != 0)

		            if ( != local7)

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerTeamData team = instance.Team
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		                ulong local12 = 0

		                .Setup(power) //(BezierParam bezier)
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreRotationConstraint/RotationData> dataList = this.dataList

		                MagicaCloth.ChunkData chunkData = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		                MagicaCloth.ChunkData chunkData2 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreRotationConstraint/RotationData> dataList2 = this.dataList
		                Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.RestoreRotationConstraint/RotationData, MagicaCloth.RestoreRotationConstraint/RotationData>()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList2 = this.refDataList
		                Unity.Collections.NativeArray`1<T> nativeArray02 = refDataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ReferenceDataIndex, MagicaCloth.ReferenceDataIndex>()
		                MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreRotationConstraint/GroupData> groupList = this.groupList

		                System.Int32 int32 = groupList.Add()
		            else
		            endif
                    
		            return -1
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreRotationConstraint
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreRotationConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreRotationConstraint/RotationData> dataList = this.dataList
		  = .

		dataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreRotationConstraint/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreRotationConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, MagicaCloth.BezierParam power, System.Single velocityInfluence)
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreRotationConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		  = .

		.Setup(power) //(BezierParam bezier)
		MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreRotationConstraint/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreRotationConstraint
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
		    Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = particle.teamIdList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = teamIdList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle2.flagList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = flagList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> depthList = particle3.depthList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = depthList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = particle4.baseRotList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = baseRotList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle5.InNextPosList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = inNextPosList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle6 = particle5.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle6.frictionList
		    Unity.Collections.NativeArray`1<T> nativeArray07 = frictionList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle7 = particle5.Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> outNextPosList = particle7.OutNextPosList
		    Unity.Collections.NativeArray`1<T> nativeArray08 = outNextPosList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle8 = particle7.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle8.posList
		    Unity.Collections.NativeArray`1<T> nativeArray09 = posList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle9 = particle7.Particle

		    System.Int32 length = particle9.Length

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.RestoreRotationConstraint/RotationJob>()
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle10 = .Particle

		    particle10.SwitchingNextPosList()
		    this. = constant58
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RestoreRotationConstraint
	System.Void .ctor()

		base..ctor()
		return


