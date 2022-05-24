Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CurrentMapZone& currentMapZone, Unity.Transforms.Translation& userPosition)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local3 == 0)
		    Unity.Entities.Entity zoneEntity = currentMapZone.ZoneEntity
		    ulong local7 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local3 == 0)

		        [instruction error - managed method being called is null]

		        if (local3 != 0)
		            Unity.Entities.Entity zoneEntity2 = currentMapZone.ZoneEntity

		            System.Boolean boolean = .HasComponent(zoneEntity2) //(Entity entity)

		            if (boolean == False)
                        goto INSN_1847417BD
                    endif

		            T item = .Item
		              = .
		            this.projectionMatrix = constant20
		              = .
		            this.projectionMatrix.c1 = 
		              = .
		            Unity.Entities.Entity zoneEntity3 = currentMapZone.ZoneEntity
		            this.projectionMatrix.c2 = constant20
		            this.cachedZoneEntity = zoneEntity3
		            this.projectionMatrix.c3 = 
		        endif
                

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		          = userPosition.
		        Unity.Mathematics.float4x4 projectionMatrix = this.projectionMatrix

		        Unity.Mathematics.float4 float4 = Unity.Mathematics.math.mul()
		        Unity.Mathematics.float4x4 projectionMatrix2 = this.projectionMatrix

		        Unity.Mathematics.float4 float42 = Unity.Mathematics.math.mul()
		        ulong local41 = 0
		        System.Int64 local42 = 256
		        if (zoneEntity < local42) System.Int32 local43 = zoneEntity.Index
		        System.Int64 local44 = 256
		        if (float42 < local44) System.Single local45 = float42.x

		        if (local41 >= local43)
                    goto INSN_18474179A
                endif

		        if (local41 >= local45)
                    goto INSN_18474178F
                endif
		        local45 -= local41
		        System.Int32 2 = 2
		         += local41

		        if (constant41 > constant44)
                    goto INSN_1847415F5
                endif
		        local45 += 7
		        local45.m_value = local45

		        INSN_1847415F5:

		        if (constant41 > constant44)
                    goto INSN_18474164D
                endif
		        local45 += 7
		        local45.m_value = local45

		        INSN_18474164D:

		        if (constant41 > constant44)
                    goto INSN_18474169E
                endif

		        INSN_18474169E:

		        if (constant41 > constant44)
                    goto INSN_1847416F6
                endif
		         += 7

		        INSN_1847416F6:
		        local41 += 4
		         += 1024
		         += 4

		        if (local41 >= local45)
                    goto INSN_18474178F
                endif
		        local41 += local41

		        if (constant41 > constant44)
                    goto INSN_184741780
                endif
		        System.Int32 7 = 7

		        INSN_184741780:
		        local41 += 1
		        local41 += 256

		        INSN_18474178F:
		        local41 += 1

		        INSN_18474179A:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RevealMapSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Mathematics.float4x4 projectionMatrix = displayClass.projectionMatrix
		Unity.Mathematics.float4 float4 = displayClass.projectionMatrix.c1
		this.cachedZoneEntity = constant1
		this.projectionMatrix = projectionMatrix
		Unity.Mathematics.float4 float42 = displayClass.projectionMatrix.c2
		this.projectionMatrix.c1 = float4
		Unity.Mathematics.float4 float43 = displayClass.projectionMatrix.c3
		this.projectionMatrix.c2 = float42
		this.projectionMatrix.c3 = float43
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RevealMapSystem/<>c__DisplayClass0_0& displayClass)
		Unity.Mathematics.float4x4 projectionMatrix = this.projectionMatrix
		Unity.Mathematics.float4 float4 = this.projectionMatrix.c1
		displayClass.cachedZoneEntity = constant1
		displayClass.projectionMatrix = projectionMatrix
		Unity.Mathematics.float4 float42 = this.projectionMatrix.c2
		displayClass.projectionMatrix.c1 = float4
		Unity.Mathematics.float4 float43 = this.projectionMatrix.c3
		displayClass.projectionMatrix.c2 = float42
		displayClass.projectionMatrix.c3 = float43
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CurrentMapZone currentMapZone = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RevealMapSystem componentSystem, ProjectM.RevealMapSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RevealMapSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.WorldZoneTextureProjectionMatrix> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Terrain.WorldZoneTextureProjectionMatrix>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_WorldZoneTextureProjectionMatrix_0 = constant12
		this._ComponentDataFromEntity_WorldZoneTextureProjectionMatrix_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.UserMapZonePackedRevealElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.UserMapZonePackedRevealElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_UserMapZonePackedRevealElement_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000131D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RevealMapSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


