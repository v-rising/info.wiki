Type: LineWorker


	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationData>()

		fixedChunkNativeArray..ctor()
		this.dataList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationRootInfo> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationRootInfo>()

		fixedChunkNativeArray2..ctor()
		this.rootInfoList = fixedChunkNativeArray2
		MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray3 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray3..ctor()
		this.rootTeamList = fixedChunkNativeArray3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationData> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationRootInfo> rootInfoList = this.rootInfoList

		rootInfoList.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> groupList = this.groupList

		groupList.Dispose()
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		rootTeamList.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean avarage, MagicaCloth.LineWorker/LineRotationData[] dataArray, MagicaCloth.LineWorker/LineRotationRootInfo[] rootInfoArray)

		if (dataArray != 0)

		    if (dataArray.Length != 0)

		        if (constant16 != 0)

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerTeamData team = instance.Team
		            MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		            MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationData> dataList = this.dataList
		            System.Int32 length = dataArray.Length

		            MagicaCloth.ChunkData chunkData = .AddChunk()
		            MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationRootInfo> rootInfoList = this.rootInfoList

		            MagicaCloth.ChunkData chunkData2 = .AddChunk()
		            MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationData> dataList2 = this.dataList
		            Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		            MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.LineWorker/LineRotationData, MagicaCloth.LineWorker/LineRotationData>()
		            MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationRootInfo> rootInfoList2 = this.rootInfoList
		            Unity.Collections.NativeArray`1<T> nativeArray02 = rootInfoList2.nativeArray0

		            MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.LineWorker/LineRotationRootInfo, MagicaCloth.LineWorker/LineRotationRootInfo>()
		            MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> groupList = this.groupList

		            System.Int32 int32 = groupList.Add()
		            MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		            MagicaCloth.ChunkData chunkData3 = .AddChunk()
		            MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList2 = this.rootTeamList

		            rootTeamList2.Fill()
		        else
		        endif
                
		        return -1
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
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
		MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> groupList = this.groupList

		T item2 = .Item
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationData> dataList = this.dataList
		  = .

		dataList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationRootInfo> rootInfoList = this.rootInfoList

		rootInfoList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> rootTeamList = this.rootTeamList

		rootTeamList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> groupList2 = this.groupList

		groupList2.Remove(teamId) //(Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
	System.Void ChangeParam(System.Int32 teamId, System.Boolean avarage)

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
	System.Void Warmup()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
	Unity.Jobs.JobHandle PreUpdate(Unity.Jobs.JobHandle jobHandle)
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
	Unity.Jobs.JobHandle PostUpdate(Unity.Jobs.JobHandle jobHandle)
		  = jobHandle.

		System.Int32 count = .Count

		if (count != 0)
		      = jobHandle.
		    ulong local3 = 0
		      = jobHandle.
		      = jobHandle.
		      = jobHandle.
		      = jobHandle.

		    MagicaCloth.PhysicsManagerTeamData team = .Team
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = teamDataList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle.flagList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle2 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle2.posList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle3 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = particle3.rotList
		      = jobHandle.

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.LineWorker/LineRotationJob>()
		    this. = constant45
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.LineWorker
	System.Void .ctor()

		base..ctor()
		return


