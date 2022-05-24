Type: TriangleWorker


	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleWorker
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.TriangleWorker/TriangleRotationData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.TriangleWorker/TriangleRotationData>()

		fixedChunkNativeArray..ctor()
		this.triangleDataList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray2..ctor()
		this.triangleIndexList = fixedChunkNativeArray2
		MagicaCloth.FixedNativeList`1<MagicaCloth.TriangleWorker/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.TriangleWorker/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleWorker
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.TriangleWorker/TriangleRotationData> triangleDataList = this.triangleDataList

		triangleDataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> triangleIndexList = this.triangleIndexList

		triangleIndexList.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.TriangleWorker/GroupData> groupList = this.groupList

		groupList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleWorker
	System.Int32 AddGroup(System.Int32 teamId, MagicaCloth.TriangleWorker/TriangleRotationData[] dataArray, System.Int32[] indexArray)

		if (dataArray != 0)

		    if (dataArray.Length != 0)

		        if (indexArray != 0)

		            if (indexArray.Length != 0)

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerTeamData team = instance.Team
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.TriangleWorker/TriangleRotationData> triangleDataList = this.triangleDataList
		                System.Int32 length = dataArray.Length

		                MagicaCloth.ChunkData chunkData = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<System.Int32> triangleIndexList = this.triangleIndexList
		                System.Int32 length2 = indexArray.Length

		                MagicaCloth.ChunkData chunkData2 = .AddChunk()
		                MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.TriangleWorker/TriangleRotationData> triangleDataList2 = this.triangleDataList
		                Unity.Collections.NativeArray`1<T> nativeArray0 = triangleDataList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.TriangleWorker/TriangleRotationData, MagicaCloth.TriangleWorker/TriangleRotationData>()
		                MagicaCloth.FixedChunkNativeArray`1<System.Int32> triangleIndexList2 = this.triangleIndexList
		                Unity.Collections.NativeArray`1<T> nativeArray02 = triangleIndexList2.nativeArray0

		                MagicaCloth.NativeArrayExtension.CopyFromFast<System.Int32, System.Int32>()
		                MagicaCloth.FixedNativeList`1<MagicaCloth.TriangleWorker/GroupData> groupList = this.groupList

		                System.Int32 int32 = groupList.Add()
		            else
		            endif
                    
		            return -1
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleWorker
	System.Void RemoveGroup(System.Int32 teamId)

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.TriangleWorker/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.TriangleWorker/TriangleRotationData> triangleDataList = this.triangleDataList

		triangleDataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> triangleIndexList = this.triangleIndexList

		triangleIndexList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.TriangleWorker/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleWorker
	System.Void Warmup()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleWorker
	Unity.Jobs.JobHandle PreUpdate(Unity.Jobs.JobHandle jobHandle)
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleWorker
	Unity.Jobs.JobHandle PostUpdate(Unity.Jobs.JobHandle jobHandle)
		  = jobHandle.

		System.Int32 count = .Count

		if (count != 0)
		      = jobHandle.
		      = count.
		      = jobHandle.
		      = count.
		      = jobHandle.
		      = count.
		      = jobHandle.

		    MagicaCloth.PhysicsManagerTeamData team = .Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> teamIdList = particle.teamIdList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = teamIdList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle2.flagList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = flagList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle3.posList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = posList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle4 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = particle4.rotList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = rotList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle5 = .Particle

		    System.Int32 length = particle5.Length

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.TriangleWorker/TriangleRotationJob>()
		    this. = constant44
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.TriangleWorker
	System.Void .ctor()

		this.Warmup()
		return


