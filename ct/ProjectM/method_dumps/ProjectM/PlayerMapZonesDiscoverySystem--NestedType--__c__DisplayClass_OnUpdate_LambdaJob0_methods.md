Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		ulong local2 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local2)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Int32 chunkEntityCount = .ChunkEntityCount
		    local1 += chunkEntityCount

		    System.Int32 chunkEntityCount2 = .ChunkEntityCount

		    System.Boolean boolean = .ExecuteChunk()

		    if (boolean != False)

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray(local1) //(EntityTypeHandle entityTypeHandle)
		        Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.User> userType = this.userType

		        Unity.Collections.NativeArray`1<ProjectM.Network.User> nativeArray2 = .GetNativeArray<ProjectM.Network.User>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		        Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.translationType

		        Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray3 = .GetNativeArray<Unity.Transforms.Translation>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		         += local1

		        System.Boolean boolean2 = ProjectM.ProgressionUtility.TryGetProgressionEntity(local1, local1, local1) //(Entity user, ComponentDataFromEntity`1 getProgressionMapper, Entity& progressionEntity)

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<T> item = local1.Item
		            System.Int64 local25 = constant8 * 136
		            Unity.Entities.EntityManager entityManager = this.entityManager

		            ProjectM.PlayerMapZonesDiscoverySystem.DiscoverZoneAtPosition()
		        endif
                
		        local1 += 1
		    endif
            
		    local1 += 1
		    local1 += 32
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.PlayerMapZonesDiscoverySystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean _WrapThisFrame = displayClass.entityRange._WrapThisFrame
		Unity.Entities.LookupCache m_Cache = displayClass.getProgressionMapper.m_Cache
		this.archetypeChunks = constant1
		ProjectM.EntityRange entityRange = displayClass.entityRange
		this.entityRange = entityRange
		this.entityRange._WrapThisFrame = _WrapThisFrame
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.User> userType = displayClass.userType
		Unity.Entities.EntityTypeHandle entityType = displayClass.entityType
		this.entityType = entityType
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.userType = userType
		this.entityManager = entityManager
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = displayClass.translationType
		this.translationType = translationType
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ProgressionMapper> getProgressionMapper = displayClass.getProgressionMapper
		this.getProgressionMapper = getProgressionMapper
		ProjectM.Tiles.SpatialLookupParams spatialLookupMap = displayClass.spatialLookupMap
		this.getProgressionMapper.m_Cache = m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = displayClass.spatialLookupMap.BoundsType
		this.spatialLookupMap = spatialLookupMap
		Unity.Entities.LookupCache m_Cache2 = displayClass.spatialLookupMap.BoundsType.m_Cache
		this.spatialLookupMap.BoundsType = boundsType
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = displayClass.spatialLookupMap.DestroyType
		this.spatialLookupMap.BoundsType.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.spatialLookupMap.DestroyType.m_Cache
		this.spatialLookupMap.DestroyType = destroyType
		this.spatialLookupMap.DestroyType.m_Cache = m_Cache3
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.PlayerMapZonesDiscoverySystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean _WrapThisFrame = this.entityRange._WrapThisFrame
		Unity.Entities.LookupCache m_Cache = this.getProgressionMapper.m_Cache
		displayClass.archetypeChunks = constant1
		ProjectM.EntityRange entityRange = this.entityRange
		displayClass.entityRange = entityRange
		displayClass.entityRange._WrapThisFrame = _WrapThisFrame
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.User> userType = this.userType
		Unity.Entities.EntityTypeHandle entityType = this.entityType
		displayClass.entityType = entityType
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.userType = userType
		displayClass.entityManager = entityManager
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.translationType
		displayClass.translationType = translationType
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ProgressionMapper> getProgressionMapper = this.getProgressionMapper
		displayClass.getProgressionMapper = getProgressionMapper
		ProjectM.Tiles.SpatialLookupParams spatialLookupMap = this.spatialLookupMap
		displayClass.getProgressionMapper.m_Cache = m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = this.spatialLookupMap.BoundsType
		displayClass.spatialLookupMap = spatialLookupMap
		Unity.Entities.LookupCache m_Cache2 = this.spatialLookupMap.BoundsType.m_Cache
		displayClass.spatialLookupMap.BoundsType = boundsType
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = this.spatialLookupMap.DestroyType
		displayClass.spatialLookupMap.BoundsType.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.spatialLookupMap.DestroyType.m_Cache
		displayClass.spatialLookupMap.DestroyType = destroyType
		displayClass.spatialLookupMap.DestroyType.m_Cache = m_Cache3
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.PlayerMapZonesDiscoverySystem componentSystem, ProjectM.PlayerMapZonesDiscoverySystem/<>c__DisplayClass5_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.DiscoveredMapZoneElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.DiscoveredMapZoneElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_DiscoveredMapZoneElement_0 = constant8
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001310$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PlayerMapZonesDiscoverySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


