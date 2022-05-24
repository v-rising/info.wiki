Type: EdgeCollisionConstraint


	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData>()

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<System.Int16> groupIndexList = this.groupIndexList

		groupIndexList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> writeBuffer = this.writeBuffer

		writeBuffer.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData> groupList = this.groupList

		groupList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, System.Single edgeRadius, MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData[] dataArray, MagicaCloth.ReferenceDataIndex[] refDataArray, System.Int32 writeBufferCount)

		if ( != 0)

		    if ( != 0)

		        if ( != 0)

		            if ( != 0)

		                if ( != 0)

		                    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                    MagicaCloth.PhysicsManagerTeamData team = instance.Team
		                    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData> dataList = this.dataList

		                    MagicaCloth.ChunkData chunkData = .AddChunk()
		                    MagicaCloth.FixedChunkNativeArray`1<System.Int16> groupIndexList = this.groupIndexList

		                    MagicaCloth.ChunkData chunkData2 = .AddChunk()
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		                    MagicaCloth.ChunkData chunkData3 = .AddChunk()
		                    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> writeBuffer = this.writeBuffer

		                    MagicaCloth.ChunkData chunkData4 = .AddChunk()
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData> dataList2 = this.dataList
		                    Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		                    MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData, MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData>()
		                    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList2 = this.refDataList
		                    Unity.Collections.NativeArray`1<T> nativeArray02 = refDataList2.nativeArray0

		                    MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.ReferenceDataIndex, MagicaCloth.ReferenceDataIndex>()
		                    MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData> groupList = this.groupList

		                    System.Int32 int32 = groupList.Add()
		                    MagicaCloth.FixedChunkNativeArray`1<System.Int16> groupIndexList2 = this.groupIndexList

		                    groupIndexList2.Fill()
		                else
		                endif
                        
		                return -1
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData> groupList = this.groupList

		MagicaCloth.MagicaPhysicsManager item2 = instance.Item
		System.IntPtr m_CachedPtr3 = item2.m_CachedPtr
		MagicaCloth.PhysicsManagerComponent component = item2.component
		MagicaCloth.PhysicsManagerParticleData particle3 = item2.particle
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData> dataList = this.dataList
		MagicaCloth.PhysicsManagerMeshData mesh3 = item2.mesh

		dataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex> refDataList = this.refDataList

		refDataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> writeBuffer = this.writeBuffer

		writeBuffer.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<System.Int16> groupIndexList = this.groupIndexList

		groupIndexList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, System.Single edgeRadius)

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint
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
		    MagicaCloth.FixedMultiNativeList`1<System.Int32> colliderList = team.colliderList
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team2 = .Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team2.teamDataList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle.flagList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> radiusList = particle2.radiusList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle3.posList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle4 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = particle4.rotList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle5 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList = particle5.InNextPosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle6 = particle5.Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> inNextRotList = particle6.InNextRotList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle7 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> localPosList = particle7.localPosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle8 = particle6.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> transformIndexList = particle8.transformIndexList
		      = runCount.

		    MagicaCloth.PhysicsManagerBoneData bone = particle6.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = bone.boneSclList
		      = runCount.
		    Unity.Collections.NativeArray`1<T> nativeArray0 = boneSclList.nativeArray0
		      = runCount.
		    particle6.transformIndexList = nativeArray0
		    particle6.transformIndexList = 
		    particle6.transformIndexList = nativeArray0
		    particle6.transformIndexList = 
		    particle6.transformIndexList = nativeArray0
		    particle6.transformIndexList = 
		    particle6.transformIndexList = nativeArray0
		    particle6.transformIndexList = nativeArray0
		    particle6.transformIndexList = 
		    particle6.transformIndexList = nativeArray0
		    particle6.transformIndexList = 
		    particle6.transformIndexList = nativeArray0
		    particle6.transformIndexList = 
		    particle6.transformIndexList = nativeArray0
		    particle6.transformIndexList = 
		    particle6.transformIndexList = 0

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionCalcJob>()
		    ulong local57 = 0
		      = runCount.
		      = local57.
		      = runCount.
		      = local57.
		      = runCount.
		      = local57.
		      = runCount.

		    MagicaCloth.PhysicsManagerTeamData team3 = .Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList2 = team3.teamDataList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle9 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = particle9.teamIdList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle10 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = particle10.flagList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle11 = .Particle

		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> inNextPosList2 = particle11.InNextPosList
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle12 = particle11.Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Single> frictionList = particle12.frictionList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = frictionList.nativeArray0
		      = runCount.

		    MagicaCloth.PhysicsManagerParticleData particle13 = particle11.Particle

		    System.Int32 length = particle13.Length

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionSumJob>()
		    this. = constant93
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.EdgeCollisionConstraint
	System.Void .ctor()

		base..ctor()
		return


