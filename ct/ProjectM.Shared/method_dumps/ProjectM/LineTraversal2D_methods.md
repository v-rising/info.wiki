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
            goto INSN_182582562
        endif

		INSN_182582562:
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
            goto INSN_1825825FB
        endif

		INSN_1825825FB:

		if (x2 <= x1)
            goto INSN_182582613
        endif

		INSN_182582613:
		x1 = local5
		this.tx = x1
		System.Single _CellSize = this._CellSize
		this.deltatx = _CellSize
		this.tx = _CellSize

		if (local17 <= local15)
            goto INSN_1825826AB
        endif

		if (constant5 <= y1)
            goto INSN_182582684
        endif

		INSN_182582684:
		y1 = local18
		this.ty = y1
		System.Single _CellSize2 = this._CellSize
		this.deltaty = _CellSize2

		INSN_1825826AB:
		this.ty = _CellSize2
		System.Single single = this.tx

		System.Boolean isNaN = System.Single.IsNaN(single) //(Single f)

		if (isNaN != False)
            goto INSN_1825826D0
        endif
		System.Single single2 = this.ty

		System.Boolean isNaN2 = System.Single.IsNaN(single2) //(Single f)

		if (isNaN2 == False)
            goto INSN_182582708
        endif

		INSN_1825826D0:
		System.Int32 iend2 = this.iend
		this.i = iend2
		System.Int32 jend2 = this.jend
		this.j = jend2

		UnityEngine.Debug.LogError("LineTraversal2D: tx or ty is NaN!") //(Object message)

		INSN_182582708:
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
                    goto INSN_1825827D7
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
                goto INSN_1825827D7
            endif
		    System.Int32 int324 = this.di
		    int323 += int324
		    this.i = int323
		    this.tx = single
		    System.Int64 local8 = 1
		    return local8

		    INSN_1825827D7:
		    ulong local9 = 0
		    return local9
		endif
        
		System.Int64 local10 = 11
		System.Object[] local11 = new System.Object[11]

		if (local13 == 0)
            goto INSN_18258283F
        endif

		if (local13 == 0)
            goto INSN_182582BE7
        endif

		INSN_18258283F:
		local11[0] = local13
		System.Single deltatx = this.deltatx

		if (local13 == 0)
            goto INSN_182582894
        endif

		if (local13 == 0)
            goto INSN_182582C07
        endif

		INSN_182582894:
		local11[1] = local13
		System.Single deltaty = this.deltaty

		if (local13 == 0)
            goto INSN_1825828E9
        endif

		if (local13 == 0)
            goto INSN_182582C27
        endif

		INSN_1825828E9:
		local11[2] = local13
		System.Int32 int325 = this.i

		if (int325 == 0)
            goto INSN_18258293A
        endif

		if (int325 == 0)
            goto INSN_182582C47
        endif

		INSN_18258293A:
		local11[3] = int325
		System.Int32 int326 = this.j
		int325 = int326

		if (int326 == 0)
            goto INSN_18258298B
        endif

		if (int326 == 0)
            goto INSN_182582C67
        endif

		INSN_18258298B:
		local11[4] = int325
		System.Single single3 = this.tx
		int325 = int326

		if (int326 == 0)
            goto INSN_1825829E0
        endif

		if (int326 == 0)
            goto INSN_182582C87
        endif

		INSN_1825829E0:
		local11[5] = int325
		System.Single single4 = this.ty
		int325 = int326

		if (int326 == 0)
            goto INSN_182582A35
        endif

		if (int326 == 0)
            goto INSN_182582CA7
        endif

		INSN_182582A35:
		local11[6] = int325
		System.Int32 iend = this.iend
		int325 = iend

		if (iend == 0)
            goto INSN_182582A86
        endif

		if (iend == 0)
            goto INSN_182582CC7
        endif

		INSN_182582A86:
		local11[7] = int325
		System.Int32 jend = this.jend
		int325 = jend

		if (jend == 0)
            goto INSN_182582AD7
        endif

		if (jend == 0)
            goto INSN_182582CE7
        endif

		INSN_182582AD7:
		local11[8] = int325
		System.Int32 int327 = this.di
		int325 = int327

		if (int327 == 0)
            goto INSN_182582B28
        endif

		if (int327 == 0)
            goto INSN_182582D07
        endif

		INSN_182582B28:
		local11[9] = int325
		System.Int32 int328 = this.dj

		if (int328 == 0)
            goto INSN_182582B79
        endif

		if (int328 == 0)
            goto INSN_182582D27
        endif

		INSN_182582B79:
		local11[10] = int328

		System.String string = System.String.Format("UpdateTraversal() iterated {0} times! deltatx: {1} deltaty: {2} i: {3} j: {4} tx: {5} ty: {6} iend: {7} jend: {8} di: {9} dj: {10}", local11) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local27 = 0
		return local27
		throw new System.NullReferenceException()

		INSN_182582BE7:

		INSN_182582C07:

		INSN_182582C27:

		INSN_182582C47:

		INSN_182582C67:

		INSN_182582C87:

		INSN_182582CA7:

		INSN_182582CC7:

		INSN_182582CE7:

		INSN_182582D07:

		INSN_182582D27:


