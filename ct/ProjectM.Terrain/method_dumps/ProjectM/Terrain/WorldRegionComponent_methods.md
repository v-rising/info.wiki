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
            goto INSN_182B2A705
        endif

		ProjectM.Terrain.WorldRegionPolygonVertex item2 = .Item

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182B2A683
        endif

		if (constant42 <= item2)
            goto INSN_182B2A687
        endif

		INSN_182B2A683:

		INSN_182B2A687:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182B2A6A9
        endif

		if (constant44 <= constant45)
            goto INSN_182B2A6AD
        endif

		INSN_182B2A6A9:

		INSN_182B2A6AD:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182B2A6D7
        endif

		if (item2 <= constant47)
            goto INSN_182B2A6DB
        endif

		INSN_182B2A6D7:

		INSN_182B2A6DB:

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182B2A6F4
        endif

		if (constant45 <= constant49)
            goto INSN_182B2A6F7
        endif

		INSN_182B2A6F4:

		INSN_182B2A6F7:
		local5 += 1

		INSN_182B2A705:
		ProjectM.Terrain.WorldRegionType worldRegion = this.WorldRegion

		System.Boolean boolean = .AddComponentData<ProjectM.Terrain.WorldRegionPolygon>()

		.Dispose()

		if (local26 != 0)
            goto INSN_182B2A7E5
        endif
		return

		INSN_182B2A7E5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldRegionComponent
	System.Void .ctor()

		UnityEngine.Color yellow = UnityEngine.Color.yellow
		this.Color = constant2

		base..ctor()
		return


