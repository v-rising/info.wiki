Type: HeightPickingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem/HeightPickingJob
	System.Void Execute(System.Int32 index)
		ulong local2 = 0
		ulong local3 = 0
		Unity.Collections.NativeArray`1<System.Boolean> halfTileResult = this.HalfTileResult

		if (constant15 != local3)
		    Unity.Mathematics.int2 totalHalfTileBoundsSize = this.TotalHalfTileBoundsSize
		    Unity.Mathematics.int2 totalHalfTileBoundsMin = this.TotalHalfTileBoundsMin
		    totalHalfTileBoundsMin += index
		    System.Single local7 =  * 0.25
		    System.Single local8 =  * 0.25

		    Unity.Physics.RaycastInput raycastInput = ProjectM.Physics.Raycasting.GetRaycastInput()
		    local7 = local8
		      = raycastInput.
		      = raycastInput.
		      = raycastInput.

		    Unity.Physics.RaycastInput raycastInput2 = ProjectM.Physics.Raycasting.GetRaycastInput()
		      = raycastInput2.
		      = raycastInput2.
		      = raycastInput2.

		    ..ctor()

		    ..ctor()

		    System.Boolean boolean = .CastRay()

		    System.Boolean boolean2 = .CastRay()

		    System.Int32 length = .Length

		    ..ctor()

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        T item = .Item
		          = .
		          = .

		        T item2 = .Item
		          = .
		          = .

		        System.Boolean boolean3 = .TryGetValue()

		        if (boolean3 != False)

		            System.Single single = Unity.Mathematics.math.max()
		            local7 = single
		        endif
                

		        .set_Item()
		        local3 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_1847C7DA2
            endif

		    T item3 = .Item
		      = .
		      = .

		    T item4 = .Item
		      = .
		      = .

		    System.Boolean boolean4 = .TryGetValue()

		    if (boolean4 == False)
                goto INSN_1847C7D70
            endif

		    System.Single single2 = Unity.Mathematics.math.max()
		    local7 = single2

		    INSN_1847C7D70:

		    .set_Item()
		    local3 += 1

		    System.Int32 length5 = .Length

		    INSN_1847C7DA2:

		    Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays(local2) //(Allocator allocator)

		    System.Int32 length6 = .Length

		    if (length6 <= 0)
                goto INSN_1847C7EAC
            endif

		    System.Boolean boolean5 = .Add()

		    .Add()
		    local3 += 1
		    System.Int32 8 = 8
		    System.Int32 4 = 4

		    System.Int32 length7 = .Length

		    INSN_1847C7EAC:
		endif
        
		return


