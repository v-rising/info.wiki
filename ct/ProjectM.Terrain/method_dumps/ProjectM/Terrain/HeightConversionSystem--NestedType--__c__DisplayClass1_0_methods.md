Type: <>c__DisplayClass1_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem/<>c__DisplayClass1_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HeightConversionSystem/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.Terrain.SubSceneTerrain subSceneTerrain, ProjectM.Terrain.BakedTerrain bakedTerrain)
		ProjectM.Terrain.HeightConversionSystem <>4__this = this.<>4__this
		ulong local5 = 0

		Unity.Entities.Entity primaryEntity = <>4__this.GetPrimaryEntity(subSceneTerrain) //(Component component)
		ProjectM.Terrain.HeightConversionSystem <>4__this2 = this.<>4__this
		ulong local9 = 0

		Unity.Entities.EntityManager dstEntityManager = <>4__this2.DstEntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkBaseTerrainHeights> buffer = .GetBuffer<ProjectM.Terrain.ChunkBaseTerrainHeights>(local9) //(Entity entity)
		ProjectM.Terrain.HeightConversionSystem <>4__this3 = this.<>4__this
		ulong local14 = 0

		Unity.Entities.EntityManager dstEntityManager2 = <>4__this3.DstEntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.ChunkBaseGameplayHeights> buffer2 = .GetBuffer<ProjectM.Terrain.ChunkBaseGameplayHeights>(local14) //(Entity entity)

		[instruction error - managed method being called is null]
		System.Int32 m_InternalCapacity = buffer2.m_InternalCapacity

		[instruction error - managed method being called is null]
		  = m_InternalCapacity.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = m_InternalCapacity.
		  = m_InternalCapacity.
		  = m_InternalCapacity.
		  = m_InternalCapacity.
		  = m_InternalCapacity.
		  = m_InternalCapacity.

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()

		if (bakedTerrain == 0)

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Terrain.HeightConversionSystem/ChunkHeightPickingJob>()
		    Unity.Collections.NativeArray`1<Unity.Jobs.JobHandle> inputDepsJobs = this.inputDepsJobs
		    inputDepsJobs.m_Buffer = constant38
		    return
		    throw new System.NullReferenceException()


