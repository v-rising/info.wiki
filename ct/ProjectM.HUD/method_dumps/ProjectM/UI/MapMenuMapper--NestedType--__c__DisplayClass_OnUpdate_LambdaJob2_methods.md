Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Terrain.MapZoneData& chunkMapZoneData, Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZonePolygonVertexElement>& polygonData, Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZoneDiscoverableElement>& discoverableElements)
		System.Int32 84 = 84
		ulong local7 = 0

		if (local7 > 1)

		    if (constant12 == 3)
		    endif
            
		    UnityEngine.Color color = chunkMapZoneData.Color

		    [instruction error - managed method being called is null]

		    if (constant19 == 0)
		          = chunkMapZoneData.
		          = chunkMapZoneData.
		          = chunkMapZoneData.

		        ProjectM.Terrain.MapZoneId zoneId = .ZoneId
		        Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> discoveredMapZones = this.discoveredMapZones
		        System.Byte zoneIndex = zoneId.ZoneIndex

		        System.Boolean boolean = ProjectM.ProgressionUtility.HasDiscoveredMapZone()

		        if (boolean != False)
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local18 = 0

		            [instruction error - managed method being called is null]

		            if (constant35 == 0)
		                Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> activeServantMissions = this.activeServantMissions

		                System.Boolean boolean2 = ProjectM.MapUtils.TryGetZoneActiveMission(chunkMapZoneData, activeServantMissions, local18) //(MapZoneData& zone, DynamicBuffer`1 activeServantMissions, ActiveServantMission& result)

		                if (boolean2 == False)
                            goto INSN_181D6E322
                        endif
		                //UNKNOWN CLASS OFFSET READ HERE
		                  = chunkMapZoneData.
		            else
		                //UNKNOWN CLASS OFFSET READ HERE
		            endif
                    

		            Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = .Reinterpret<Unity.Mathematics.float2>()

		            Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		            UnityEngine.UI.RawImage mapTexture = this.mapTexture

		            UnityEngine.RectTransform rectTransform = mapTexture.rectTransform

		            System.Boolean boolean3 = ProjectM.UI.MapMenuMapper.CheckShowPolygon()

		            if (boolean3 == False)
                        goto INSN_181D6E745
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE
		              = rectTransform.
		            ulong local36 = 0

		            System.Boolean element = rectTransform.GetElement()
		            UnityEngine.UI.RawImage mapTexture2 = this.mapTexture

		            UnityEngine.RectTransform rectTransform2 = mapTexture2.rectTransform
		            UnityEngine.Texture2D revealMaskTexture = this.revealMaskTexture

		            System.Boolean isPositionInRevealedArea = ProjectM.UI.MapMenuMapper.IsPositionInRevealedArea(rectTransform2, revealMaskTexture, local36) //(RectTransform rectTransform, Texture2D revealMaskTexture, Vector2 anchoredPosition)

		            UnityEngine.Matrix4x4 matrix4x4 = Unity.Mathematics.float4x4.op_Implicit()
		            UnityEngine.Vector2 mapMousePosition = this.mapMousePosition
		            System.Single single = this.mapMousePosition.y
		            System.Single single2 = matrix4x4.m03

		            System.Boolean boolean4 = zoneIndex.SetData()
		              = zoneIndex.

		            [instruction error - managed method being called is null]
		            UnityEngine.Texture2D revealMaskTexture2 = this.revealMaskTexture

		            boolean4.SetTexture("_RevealAlphaTexture", revealMaskTexture2) //(String name, Texture value)
		              = boolean4.

		            [instruction error - managed method being called is null]
		            ulong local65 = 0

		            .SetVector("_VisionData", local65) //(String name, Vector4 value)

		            if (boolean4 == False)
                        goto INSN_181D6E745
                    endif
		            this.tooltipType = 1
		            this.tooltipType = 2
		            ProjectM.PrefabGUID servantMissionAsset = chunkMapZoneData.ServantMissionAsset
		              = chunkMapZoneData.
		              = chunkMapZoneData.
		              = chunkMapZoneData.
		            System.Single single3 = chunkMapZoneData.Color.b
		            this.mapZoneTooltipData = single3
		            this. = single2
		            this. = single3
		            this. = single2
		            this.mapZoneTooltipData.ZoneData.Color = single3
		            this.mapZoneTooltipData.ZoneData.ChunkCoordinate = single2
		            this. = single3
		            this.mapZoneTooltipData.ZoneBonds.m_Extents.z = servantMissionAsset
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals2 = displayClass.CS$<>8__locals2
		ProjectM.UI.MapMenuMapper <>4__this = cS$<>8__locals2.<>4__this
		this.<>4__this = <>4__this
		Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> discoveredMapZones = displayClass.discoveredMapZones
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals22 = displayClass.CS$<>8__locals2
		this.discoveredMapZones = discoveredMapZones
		Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> activeServantMissions = displayClass.activeServantMissions
		this.activeServantMissions = activeServantMissions
		UnityEngine.UI.RawImage mapTexture = cS$<>8__locals22.mapTexture
		this.mapTexture = mapTexture
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals23 = displayClass.CS$<>8__locals2
		UnityEngine.Texture2D revealMaskTexture = cS$<>8__locals23.revealMaskTexture
		this.revealMaskTexture = revealMaskTexture
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals24 = displayClass.CS$<>8__locals2
		UnityEngine.Matrix4x4 worldToAnchoredSpace = cS$<>8__locals24.worldToAnchoredSpace
		System.Single single = cS$<>8__locals24.worldToAnchoredSpace.m01
		this.worldToAnchoredSpace = worldToAnchoredSpace
		System.Single single2 = cS$<>8__locals24.worldToAnchoredSpace.m02
		this.worldToAnchoredSpace.m01 = single
		System.Single single3 = cS$<>8__locals24.worldToAnchoredSpace.m03
		this.worldToAnchoredSpace.m02 = single2
		UnityEngine.Vector2 mapMousePosition = displayClass.mapMousePosition
		this.mapMousePosition = mapMousePosition
		Unity.Mathematics.float4x4 projectionMatrix = cS$<>8__locals24.projectionMatrix
		this.worldToAnchoredSpace.m03 = single3
		System.Single single4 = displayClass.mapMousePosition.y
		this.projectionMatrix = projectionMatrix
		Unity.Mathematics.float4 float4 = cS$<>8__locals24.projectionMatrix.c2
		this.mapMousePosition.y = single4
		Unity.Mathematics.float4 float42 = cS$<>8__locals24.projectionMatrix.c1
		this.projectionMatrix.c1 = float42
		Unity.Mathematics.float4 float43 = cS$<>8__locals24.projectionMatrix.c3
		ProjectM.UI.MapTooltipType tooltipType = displayClass.tooltipType
		this.projectionMatrix.c2 = float4
		this.tooltipType = tooltipType
		ProjectM.UI.MapZoneTooltipData mapZoneTooltipData = displayClass.mapZoneTooltipData
		System.Single single5 = displayClass.mapZoneTooltipData.ZoneBonds.m_Extents.z
		this.projectionMatrix.c3 = float43
		  = displayClass.
		this.mapZoneTooltipData = mapZoneTooltipData
		  = displayClass.
		this. = float43
		  = displayClass.
		this. = mapZoneTooltipData
		UnityEngine.Color color = displayClass.mapZoneTooltipData.ZoneData.Color
		this. = float43
		ProjectM.Terrain.TerrainChunk chunkCoordinate = displayClass.mapZoneTooltipData.ZoneData.ChunkCoordinate
		this.mapZoneTooltipData.ZoneData.Color = color
		  = displayClass.
		this.mapZoneTooltipData.ZoneData.ChunkCoordinate = chunkCoordinate
		this. = color
		this.mapZoneTooltipData.ZoneBonds.m_Extents.z = single5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals2 = displayClass.CS$<>8__locals2
		cS$<>8__locals2.<>4__this = constant2
		Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement> discoveredMapZones = this.discoveredMapZones
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals22 = displayClass.CS$<>8__locals2
		UnityEngine.UI.RawImage mapTexture = this.mapTexture
		displayClass.discoveredMapZones = discoveredMapZones
		Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> activeServantMissions = this.activeServantMissions
		displayClass.activeServantMissions = activeServantMissions
		cS$<>8__locals22.mapTexture = mapTexture
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals23 = displayClass.CS$<>8__locals2
		UnityEngine.Texture2D revealMaskTexture = this.revealMaskTexture
		cS$<>8__locals23.revealMaskTexture = revealMaskTexture
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals24 = displayClass.CS$<>8__locals2
		UnityEngine.Matrix4x4 worldToAnchoredSpace = this.worldToAnchoredSpace
		System.Single single = this.worldToAnchoredSpace.m01
		cS$<>8__locals24.worldToAnchoredSpace = worldToAnchoredSpace
		System.Single single2 = this.worldToAnchoredSpace.m02
		cS$<>8__locals24.worldToAnchoredSpace.m01 = single
		System.Single single3 = this.worldToAnchoredSpace.m03
		cS$<>8__locals24.worldToAnchoredSpace.m02 = single2
		UnityEngine.Vector2 mapMousePosition = this.mapMousePosition
		cS$<>8__locals24.worldToAnchoredSpace.m03 = single3
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals25 = displayClass.CS$<>8__locals2
		System.Single single4 = this.mapMousePosition.y
		displayClass.mapMousePosition = mapMousePosition
		displayClass.mapMousePosition.y = single4
		Unity.Mathematics.float4x4 projectionMatrix = this.projectionMatrix
		Unity.Mathematics.float4 float4 = this.projectionMatrix.c1
		cS$<>8__locals25.projectionMatrix = projectionMatrix
		Unity.Mathematics.float4 float42 = this.projectionMatrix.c2
		cS$<>8__locals25.projectionMatrix.c1 = float4
		Unity.Mathematics.float4 float43 = this.projectionMatrix.c3
		cS$<>8__locals25.projectionMatrix.c2 = float42
		ProjectM.UI.MapZoneTooltipData mapZoneTooltipData = this.mapZoneTooltipData
		cS$<>8__locals25.projectionMatrix.c3 = float43
		ProjectM.UI.MapTooltipType tooltipType = this.tooltipType
		  = this.
		displayClass.tooltipType = tooltipType
		System.Single single5 = this.mapZoneTooltipData.ZoneBonds.m_Extents.z
		displayClass.mapZoneTooltipData = mapZoneTooltipData
		  = this.
		displayClass. = float43
		  = this.
		displayClass. = mapZoneTooltipData
		UnityEngine.Color color = this.mapZoneTooltipData.ZoneData.Color
		displayClass. = float43
		ProjectM.Terrain.TerrainChunk chunkCoordinate = this.mapZoneTooltipData.ZoneData.ChunkCoordinate
		displayClass.mapZoneTooltipData.ZoneData.Color = color
		  = this.
		displayClass.mapZoneTooltipData.ZoneData.ChunkCoordinate = chunkCoordinate
		displayClass. = color
		displayClass.mapZoneTooltipData.ZoneBonds.m_Extents.z = single5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Terrain.MapZonePolygonVertexElement> runtime_polygonData = runtimes.runtime_polygonData
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Terrain.MapZoneData mapZoneData = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.UI.MapMenuMapper componentSystem, ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MapMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass46_2 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


