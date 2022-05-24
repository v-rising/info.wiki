Type: AdjustRotationWorker


	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
	System.Void Create()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.AdjustRotationWorker/AdjustRotationData> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.AdjustRotationWorker/AdjustRotationData>()

		fixedChunkNativeArray..ctor()
		this.dataList = fixedChunkNativeArray
		MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData>()

		fixedNativeList..ctor()
		this.groupList = fixedNativeList
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> exNativeMultiHashMap = new MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32>()

		exNativeMultiHashMap..ctor()
		this.particleMap = exNativeMultiHashMap



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
	System.Void Release()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.AdjustRotationWorker/AdjustRotationData> dataList = this.dataList

		dataList.Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData> groupList = this.groupList

		groupList.Dispose()
		MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> particleMap = this.particleMap

		particleMap.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
	System.Int32 AddGroup(System.Int32 teamId, System.Boolean active, System.Int32 adjustMode, Unity.Mathematics.float3 axisRotationPower, MagicaCloth.AdjustRotationWorker/AdjustRotationData[] dataArray)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.MagicaPhysicsManager item = instance.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr
		instance. = constant16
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
		instance. = constant17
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
		  = active.

		if (adjustMode != 0)
		      = adjustMode.

		    if (active != False)
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.AdjustRotationWorker/AdjustRotationData> dataList = this.dataList

		        MagicaCloth.ChunkData chunkData = instance.AddChunk()
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.AdjustRotationWorker/AdjustRotationData> dataList2 = this.dataList
		        Unity.Collections.NativeArray`1<T> nativeArray0 = dataList2.nativeArray0

		        MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.AdjustRotationWorker/AdjustRotationData, MagicaCloth.AdjustRotationWorker/AdjustRotationData>()
		        ulong local30 = 0
		          = adjustMode.

		        if (local30 < chunkData)
		            MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> particleMap = this.particleMap
		            System.Int32 0 = 0
		            nativeArray0 += active
		            local27 += local30

		            particleMap.Add()
		            local30 += 1
		        endif
                
		        MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData> groupList = this.groupList

		        System.Int32 int32 = groupList.Add()
		        return int32
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
	System.Void RemoveGroup(System.Int32 teamId)

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData> teamDataList = team.teamDataList

		MagicaCloth.MagicaPhysicsManager item = instance.Item
		System.IntPtr m_CachedPtr = item.m_CachedPtr
		teamDataList. = constant16
		MagicaCloth.PhysicsManagerParticleData particle = item.particle
		teamDataList. = m_CachedPtr
		MagicaCloth.PhysicsManagerMeshData mesh = item.mesh
		teamDataList. = particle
		MagicaCloth.PhysicsManagerWindData wind = item.wind
		teamDataList. = mesh
		MagicaCloth.PhysicsManagerCompute compute = item.compute
		teamDataList. = wind
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate = item.OnPostUpdate
		teamDataList. = compute
		teamDataList. = onPostUpdate
		  = item.
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate2 = instance.OnPostUpdate
		teamDataList. = onPostUpdate
		System.IntPtr m_CachedPtr2 = instance.m_CachedPtr
		teamDataList. = constant17
		MagicaCloth.PhysicsManagerParticleData particle2 = instance.particle
		teamDataList.nativeArray0 = m_CachedPtr2
		MagicaCloth.PhysicsManagerMeshData mesh2 = instance.mesh
		teamDataList.nativeArray1 = particle2
		MagicaCloth.PhysicsManagerWindData wind2 = instance.wind
		teamDataList.nativeLength = mesh2
		MagicaCloth.PhysicsManagerCompute compute2 = instance.compute
		teamDataList. = wind2
		System.IntPtr m_CachedPtr3 = item.m_CachedPtr
		teamDataList. = compute2
		teamDataList. = onPostUpdate2
		instance. = constant18
		MagicaCloth.PhysicsManagerParticleData particle3 = item.particle
		instance. = m_CachedPtr3
		MagicaCloth.PhysicsManagerMeshData mesh3 = item.mesh
		instance. = particle3
		MagicaCloth.PhysicsManagerWindData wind3 = item.wind
		instance. = mesh3
		MagicaCloth.PhysicsManagerCompute compute3 = item.compute
		instance. = wind3
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate3 = item.OnPostUpdate
		instance. = compute3
		  = item.
		instance. = onPostUpdate3
		instance. = compute3
		MagicaCloth.PhysicsManagerPostUpdateEvent onPostUpdate4 = item.OnPostUpdate
		System.IntPtr m_CachedPtr4 = item.m_CachedPtr
		instance. = constant19
		MagicaCloth.PhysicsManagerParticleData particle4 = item.particle
		instance.m_CachedPtr = m_CachedPtr4
		MagicaCloth.PhysicsManagerMeshData mesh4 = item.mesh
		instance.particle = particle4
		MagicaCloth.PhysicsManagerWindData wind4 = item.wind
		instance.mesh = mesh4
		MagicaCloth.PhysicsManagerCompute compute4 = item.compute
		instance.wind = wind4
		instance.compute = compute4
		instance.OnPostUpdate = onPostUpdate4
		MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		  = .

		if ( > 0)
		      = .
		      = .

		    if ( > 0)
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.AdjustRotationWorker/AdjustRotationData> dataList = this.dataList

		        T item3 = .Item
		        MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32> particleMap = this.particleMap
		          = .
		        local40 += 

		        particleMap.Remove()
		        teamId += 1
		        teamId -= 
		    endif
            
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.AdjustRotationWorker/AdjustRotationData> dataList2 = this.dataList

		    dataList2.RemoveChunk()
		endif
        
		MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData> groupList2 = this.groupList

		groupList2.Remove()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
	System.Void ChangeParam(System.Int32 teamId, System.Boolean active, System.Int32 adjustMode, Unity.Mathematics.float3 axisRotationPower)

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
		MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData> groupList = this.groupList

		T item2 = .Item
		  = .
		MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData> groupList2 = this.groupList

		groupList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
	System.Void Warmup()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
	Unity.Jobs.JobHandle PreUpdate(Unity.Jobs.JobHandle jobHandle)
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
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
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> basePosList = particle3.basePosList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = basePosList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle4 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> baseRotList = particle4.baseRotList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = baseRotList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle5 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> posList = particle5.posList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = posList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle6 = .Particle
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> rotList = particle6.rotList
		    Unity.Collections.NativeArray`1<T> nativeArray07 = rotList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerParticleData particle7 = .Particle

		    System.Int32 length = particle7.Length

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.AdjustRotationWorker/AdjustRotationJob>()
		    this. = constant50
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AdjustRotationWorker
	System.Void .ctor()

		base.OnCreateForCompiler()
		return


