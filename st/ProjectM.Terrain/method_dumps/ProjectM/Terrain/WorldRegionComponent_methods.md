Type: WorldRegionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRegionComponent
	UnityEngine.Color GetPolygonDisplayColor()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRegionComponent
	System.Int32 get_ColorPriority()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRegionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		UnityEngine.Debug.Log("Convertion Region") //(Object message)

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
            goto INSN_1811F92C5
        endif

		ProjectM.Terrain.WorldRegionPolygonVertex item2 = .Item

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1811F9243
        endif

		if (constant42 <= item2)
            goto INSN_1811F9247
        endif

		INSN_1811F9243:

		INSN_1811F9247:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1811F9269
        endif

		if (constant44 <= constant45)
            goto INSN_1811F926D
        endif

		INSN_1811F9269:

		INSN_1811F926D:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1811F9297
        endif

		if (item2 <= constant47)
            goto INSN_1811F929B
        endif

		INSN_1811F9297:

		INSN_1811F929B:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_1811F92B4
        endif

		if (constant45 <= constant49)
            goto INSN_1811F92B7
        endif

		INSN_1811F92B4:

		INSN_1811F92B7:
		local5 += 1

		INSN_1811F92C5:
		ProjectM.Terrain.WorldRegionType worldRegion = this.WorldRegion

		System.Boolean boolean = .AddComponentData<ProjectM.Terrain.WorldRegionPolygon>()

		.Dispose()

		if (local26 != 0)
            goto INSN_1811F93A5
        endif
		return

		INSN_1811F93A5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRegionComponent
	System.Void .ctor()

		UnityEngine.Color yellow = UnityEngine.Color.yellow
		this.Color = constant2

		base..ctor()
		return


