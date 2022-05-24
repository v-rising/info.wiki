Type: WaypointRegionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WaypointRegionComponent
	UnityEngine.Color GetPolygonDisplayColor()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WaypointRegionComponent
	System.Int32 get_ColorPriority()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WaypointRegionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		UnityEngine.Debug.Log("Convertion Waypoint Region") //(Object message)

		ProjectM.Terrain.WorldMapPolygonComponent component = base.GetComponent<ProjectM.Terrain.WorldMapPolygonComponent>()
		System.Int32 3 = 3

		Unity.Collections.NativeList`1<Unity.Mathematics.float2> nativePolygon = .GetNativePolygon()

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.WorldRegionPolygonVertex> dynamicBuffer = .AddBuffer<ProjectM.Terrain.WorldRegionPolygonVertex>()

		System.Int32 length = .Length

		if (local5 < length)

		    Unity.Mathematics.float2 item = .Item

		    System.Int32 int32 = .Add(local5) //(T elem)
		    local5 += 1
		endif
        

		System.Int32 length2 = .Length

		if (local5 >= length2)
            goto INSN_182B220A5
        endif

		ProjectM.Terrain.WorldRegionPolygonVertex item2 = .Item

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182B22023
        endif

		if (constant42 <= item2)
            goto INSN_182B22027
        endif

		INSN_182B22023:

		INSN_182B22027:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182B22049
        endif

		if (constant44 <= constant45)
            goto INSN_182B2204D
        endif

		INSN_182B22049:

		INSN_182B2204D:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182B22077
        endif

		if (item2 <= constant47)
            goto INSN_182B2207B
        endif

		INSN_182B22077:

		INSN_182B2207B:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182B22094
        endif

		if (constant45 <= constant49)
            goto INSN_182B22097
        endif

		INSN_182B22094:

		INSN_182B22097:
		local5 += 1

		INSN_182B220A5:
		System.Single single = this.WaypointChunkPosition.z

		System.Boolean boolean = .AddComponentData<ProjectM.Terrain.WaypointRegionPolygon>(entity, local4) //(Entity entity, T componentData)

		.Dispose()

		if (local26 != 0)
            goto INSN_182B221A6
        endif
		return

		INSN_182B221A6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WaypointRegionComponent
	System.Void .ctor()

		UnityEngine.Color yellow = UnityEngine.Color.yellow
		this.Color = constant2

		base..ctor()
		return


