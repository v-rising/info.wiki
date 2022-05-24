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
            goto INSN_1811F0C65
        endif

		ProjectM.Terrain.WorldRegionPolygonVertex item2 = .Item

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1811F0BE3
        endif

		if (constant42 <= item2)
            goto INSN_1811F0BE7
        endif

		INSN_1811F0BE3:

		INSN_1811F0BE7:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1811F0C09
        endif

		if (constant44 <= constant45)
            goto INSN_1811F0C0D
        endif

		INSN_1811F0C09:

		INSN_1811F0C0D:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1811F0C37
        endif

		if (item2 <= constant47)
            goto INSN_1811F0C3B
        endif

		INSN_1811F0C37:

		INSN_1811F0C3B:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1811F0C54
        endif

		if (constant45 <= constant49)
            goto INSN_1811F0C57
        endif

		INSN_1811F0C54:

		INSN_1811F0C57:
		local5 += 1

		INSN_1811F0C65:
		System.Single single = this.WaypointChunkPosition.z

		System.Boolean boolean = .AddComponentData<ProjectM.Terrain.WaypointRegionPolygon>(entity, local4) //(Entity entity, T componentData)

		.Dispose()

		if (local26 != 0)
            goto INSN_1811F0D66
        endif
		return

		INSN_1811F0D66:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WaypointRegionComponent
	System.Void .ctor()

		UnityEngine.Color yellow = UnityEngine.Color.yellow
		this.Color = constant2

		base..ctor()
		return


