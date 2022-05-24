Type: LineTraversal2D


	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversal2D
	System.Int32 get_X()
		System.Int32 int32 = this.i
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversal2D
	System.Int32 get_Y()
		System.Int32 int32 = this.j
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversal2D
	Unity.Mathematics.int2 get_XY()
		System.Int32 int32 = this.i
		System.Int32 int322 = this.j
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversal2D
	System.Void .ctor(System.Single cellSize, System.Int32 gridSizeX, System.Int32 gridSizeY)
		ulong local4 = 0
		this._CellSize = cellSize
		this.ty = local4
		this.deltatx = local4
		this.di = local4
		this.i = local4
		this.iend = local4
		this.iterations = local4
		this._GridSizeX = gridSizeX
		this._GridSizeY = gridSizeY

		UnityEngine.Debug.LogError("_CellSize is 0. Not allowed.") //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversal2D
	System.Void InitializeTraversal(System.Single x1, System.Single x2, System.Single y1, System.Single y2)
		ulong local6 = 0
		System.Int32 1 = 1
		x1 = y1
		this.i = "LineTraversal2D: tx or ty is NaN!"
		x1 = x2
		this.j = "LineTraversal2D: tx or ty is NaN!"
		this.iend = "LineTraversal2D: tx or ty is NaN!"
		this.jend = "LineTraversal2D: tx or ty is NaN!"

		if (x2 > x1)
		else
		endif
        
		this.di = local6

		if (constant5 > y1)
            goto INSN_180DA84A2
        endif

		INSN_180DA84A2:
		this.dj = local6
		System.Int32 int32 = this.j
		System.Int32 _GridSizeY = this._GridSizeY
		System.Int32 jend = this.jend
		System.Int32 local10 = _GridSizeY - 1
		if (int32 >= _GridSizeY) int32 = local10
		this.j = local6
		System.Int32 int322 = this.i
		System.Int32 _GridSizeX = this._GridSizeX
		this.jend = local10
		System.Int32 iend = this.iend
		System.Int32 local14 = _GridSizeX - 1
		if (int322 >= _GridSizeX) int322 = local14
		this.i = local6
		this.iterations = local6
		ulong local15 = 0
		this.iend = local14

		if (x2 > local15)
            goto INSN_180DA853B
        endif

		INSN_180DA853B:

		if (x2 <= x1)
            goto INSN_180DA8553
        endif

		INSN_180DA8553:
		x1 = local5
		this.tx = x1
		System.Single _CellSize = this._CellSize
		this.deltatx = _CellSize
		this.tx = _CellSize

		if (local17 <= local15)
            goto INSN_180DA85EB
        endif

		if (constant5 <= y1)
            goto INSN_180DA85C4
        endif

		INSN_180DA85C4:
		y1 = local18
		this.ty = y1
		System.Single _CellSize2 = this._CellSize
		this.deltaty = _CellSize2

		INSN_180DA85EB:
		this.ty = _CellSize2
		System.Single single = this.tx

		System.Boolean isNaN = System.Single.IsNaN(single) //(Single f)

		if (isNaN != False)
            goto INSN_180DA8610
        endif
		System.Single single2 = this.ty

		System.Boolean isNaN2 = System.Single.IsNaN(single2) //(Single f)

		if (isNaN2 == False)
            goto INSN_180DA8648
        endif

		INSN_180DA8610:
		System.Int32 iend2 = this.iend
		this.i = iend2
		System.Int32 jend2 = this.jend
		this.j = jend2

		UnityEngine.Debug.LogError("LineTraversal2D: tx or ty is NaN!") //(Object message)

		INSN_180DA8648:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LineTraversal2D
	System.Boolean UpdateTraversal()
		this.iterations = "UpdateTraversal() iterated {0} times! deltatx: {1} deltaty: {2} i: {3} j: {4} tx: {5} ty: {6} iend: {7} jend: {8} di: {9} dj: {10}"

		if (constant8 < 0x2710)
		    System.Single single = this.tx
		    System.Single single2 = this.ty

		    if (single2 < single)
		        System.Int32 int32 = this.j

		        if (int32 == this.jend)
                    goto INSN_180DA8717
                endif
		        System.Int32 int322 = this.dj
		        int32 += int322
		        this.j = int32
		        System.Int64 local5 = 1
		        this.ty = single2
		        return local5
		    endif
            
		    System.Int32 int323 = this.i

		    if (int323 == this.iend)
                goto INSN_180DA8717
            endif
		    System.Int32 int324 = this.di
		    int323 += int324
		    this.i = int323
		    this.tx = single
		    System.Int64 local8 = 1
		    return local8

		    INSN_180DA8717:
		    ulong local9 = 0
		    return local9
		endif
        
		System.Int64 local10 = 11
		System.Object[] local11 = new System.Object[11]

		if (local13 == 0)
            goto INSN_180DA877F
        endif

		if (local13 == 0)
            goto INSN_180DA8B27
        endif

		INSN_180DA877F:
		local11[0] = local13
		System.Single deltatx = this.deltatx

		if (local13 == 0)
            goto INSN_180DA87D4
        endif

		if (local13 == 0)
            goto INSN_180DA8B47
        endif

		INSN_180DA87D4:
		local11[1] = local13
		System.Single deltaty = this.deltaty

		if (local13 == 0)
            goto INSN_180DA8829
        endif

		if (local13 == 0)
            goto INSN_180DA8B67
        endif

		INSN_180DA8829:
		local11[2] = local13
		System.Int32 int325 = this.i

		if (int325 == 0)
            goto INSN_180DA887A
        endif

		if (int325 == 0)
            goto INSN_180DA8B87
        endif

		INSN_180DA887A:
		local11[3] = int325
		System.Int32 int326 = this.j
		int325 = int326

		if (int326 == 0)
            goto INSN_180DA88CB
        endif

		if (int326 == 0)
            goto INSN_180DA8BA7
        endif

		INSN_180DA88CB:
		local11[4] = int325
		System.Single single3 = this.tx
		int325 = int326

		if (int326 == 0)
            goto INSN_180DA8920
        endif

		if (int326 == 0)
            goto INSN_180DA8BC7
        endif

		INSN_180DA8920:
		local11[5] = int325
		System.Single single4 = this.ty
		int325 = int326

		if (int326 == 0)
            goto INSN_180DA8975
        endif

		if (int326 == 0)
            goto INSN_180DA8BE7
        endif

		INSN_180DA8975:
		local11[6] = int325
		System.Int32 iend = this.iend
		int325 = iend

		if (iend == 0)
            goto INSN_180DA89C6
        endif

		if (iend == 0)
            goto INSN_180DA8C07
        endif

		INSN_180DA89C6:
		local11[7] = int325
		System.Int32 jend = this.jend
		int325 = jend

		if (jend == 0)
            goto INSN_180DA8A17
        endif

		if (jend == 0)
            goto INSN_180DA8C27
        endif

		INSN_180DA8A17:
		local11[8] = int325
		System.Int32 int327 = this.di
		int325 = int327

		if (int327 == 0)
            goto INSN_180DA8A68
        endif

		if (int327 == 0)
            goto INSN_180DA8C47
        endif

		INSN_180DA8A68:
		local11[9] = int325
		System.Int32 int328 = this.dj

		if (int328 == 0)
            goto INSN_180DA8AB9
        endif

		if (int328 == 0)
            goto INSN_180DA8C67
        endif

		INSN_180DA8AB9:
		local11[10] = int328

		System.String string = System.String.Format("UpdateTraversal() iterated {0} times! deltatx: {1} deltaty: {2} i: {3} j: {4} tx: {5} ty: {6} iend: {7} jend: {8} di: {9} dj: {10}", local11) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local27 = 0
		return local27
		throw new System.NullReferenceException()

		INSN_180DA8B27:

		INSN_180DA8B47:

		INSN_180DA8B67:

		INSN_180DA8B87:

		INSN_180DA8BA7:

		INSN_180DA8BC7:

		INSN_180DA8BE7:

		INSN_180DA8C07:

		INSN_180DA8C27:

		INSN_180DA8C47:

		INSN_180DA8C67:


