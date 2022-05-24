Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(System.Int32 entityInQueryIndex)
		ulong local3 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		T item = .Item
		  = .

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1806732BC
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local8 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.Terrain.MapZonePolygonVertexElement item3 = .Item

		        [instruction error - managed method being called is null]

		        if (item3 == 0)

		            if ( > item3)
		            endif
                    
		        endif
                

		        [instruction error - managed method being called is null]

		        if (item3 != 0)
                    goto INSN_180672B84
                endif

		        if ( <= constant44)
                    goto INSN_180672B88
                endif

		        INSN_180672B84:

		        INSN_180672B88:

		        [instruction error - managed method being called is null]

		        if (item3 != 0)
                    goto INSN_180672BB6
                endif

		        if (item3 <= constant44)
                    goto INSN_180672BBA
                endif

		        INSN_180672BB6:

		        INSN_180672BBA:

		        [instruction error - managed method being called is null]

		        if (item3 != 0)
                    goto INSN_180672BD5
                endif

		        if (constant44 <= item3)
                    goto INSN_180672BD8
                endif

		        INSN_180672BD5:

		        INSN_180672BD8:
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    T item4 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Mathematics.float4 float4 = Unity.Mathematics.math.mul()
		      = .
		      = .

		    Unity.Mathematics.float4 float42 = Unity.Mathematics.math.mul()
		      = .
		      = .

		    Unity.Mathematics.float4 float43 = Unity.Mathematics.math.mul()
		    ulong local41 = 0
		    System.Int64 local44 = 256

		    Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		    Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.inverse()

		    Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer2 = .Reinterpret<Unity.Mathematics.float2>()

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()

		    if (local8 >= local44)
                goto INSN_18067323D
            endif

		    if (local8 >= this)
                goto INSN_180673232
            endif
		    local8 += local8

		    Unity.Mathematics.float4 float44 = Unity.Mathematics.math.mul()

		    System.Single single = ProjectM.Terrain.PolygonUtilities.DistanceToPolygon()

		    Unity.Mathematics.float4 float45 = Unity.Mathematics.math.mul()
		    ulong local70 = 0

		    [instruction error - managed method being called is null]
		    local8 += 1
		    local8 += 256
		    local8.m_value = single

		    INSN_180673232:
		    local8 += 1

		    INSN_18067323D:
		endif
        
		return

		INSN_1806732BC:
		entityInQueryIndex += entityInQueryIndex
		System.Int64 local72 = 4
		System.Object[] local73 = new System.Object[4]

		if (local74 == 0)
            goto INSN_180673321
        endif

		if (local74 == 0)
            goto INSN_18067348D
        endif

		INSN_180673321:
		local73[0] = local74

		if (local75 == 0)
            goto INSN_180673377
        endif

		if (local75 == 0)
            goto INSN_1806734AD
        endif

		INSN_180673377:
		local73[1] = local75

		if (local75 == 0)
            goto INSN_1806733CA
        endif

		if (local75 == 0)
            goto INSN_1806734CD
        endif

		INSN_1806733CA:
		local73[2] = local75

		if (local76 == constant163)
            goto INSN_180673420
        endif

		if (local76 == constant165)
            goto INSN_1806734ED
        endif

		INSN_180673420:
		local73[3] = local76

		System.String string = System.String.Format("mapZoneEntity ({0}, {1}) is missing MapZonePolygonVertexElement ZoneId: {2} ZoneIndex: {3}", local73) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.IndexOutOfRangeException()

		INSN_18067348D:

		INSN_1806734AD:

		INSN_1806734CD:

		INSN_1806734ED:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> mapZoneEntities = displayClass.mapZoneEntities
		Unity.Entities.Entity userEntity = displayClass.userEntity
		  = displayClass.
		this.userEntity = userEntity
		this.mapZoneEntities = mapZoneEntities
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.MapZonePolygonVertexElement> getMapZonePolygonVertexElement = displayClass.getMapZonePolygonVertexElement
		this.getMapZonePolygonVertexElement = getMapZonePolygonVertexElement
		this. = 
		this.events = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.Entity userEntity = this.userEntity
		  = this.
		displayClass.userEntity = userEntity
		displayClass.mapZoneEntities = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.MapZonePolygonVertexElement> getMapZonePolygonVertexElement = this.getMapZonePolygonVertexElement
		displayClass.getMapZonePolygonVertexElement = getMapZonePolygonVertexElement
		displayClass. = 
		Unity.Collections.NativeArray`1<ProjectM.Network.MapZoneDiscoveredEvent> events = this.events
		displayClass.events = events
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    System.Int32 int32 = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(int32) //(Int32 entityInQueryIndex)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.RevealDiscoveredMapZonePresentationSystem componentSystem, ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RevealDiscoveredMapZonePresentationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CurrentMapZone> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CurrentMapZone>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CurrentMapZone_0 = constant14
		this._ComponentDataFromEntity_CurrentMapZone_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.WorldZoneTextureProjectionMatrix> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Terrain.WorldZoneTextureProjectionMatrix>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_WorldZoneTextureProjectionMatrix_1 = constant17
		this._ComponentDataFromEntity_WorldZoneTextureProjectionMatrix_1.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.RevealedMap_Client> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.RevealedMap_Client>()
		  = bufferFromEntity.
		this._BufferFromEntity_RevealedMap_Client_2 = constant19
		this. = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.RevealDiscoveredMapZonePresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


