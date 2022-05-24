Type: Square


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Square
	System.String ToString()
		System.Object[] local1 = new System.Object[4]
		System.UInt64 shash = this.shash

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_182086A2B
            endif
		endif
        
		local1[0] = local1
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Triangle> triangleList = this.triangleList

		if ( > 0)
            goto INSN_182086918
        endif
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182086918:
		T[] _items = triangleList._items
		T local6 = _items[0]

		if (local6 == 0)
            goto INSN_18208693D
        endif

		if (_items == 0)
            goto INSN_182086A4B
        endif

		INSN_18208693D:
		local1[1] = local6
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Triangle> triangleList2 = this.triangleList

		if ( > 1)
            goto INSN_182086970
        endif
		ulong local8 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182086970:
		T[] _items2 = triangleList2._items
		T local10 = _items2[1]

		if (local10 == 0)
            goto INSN_182086995
        endif

		if (_items2 == 0)
            goto INSN_182086A6B
        endif

		INSN_182086995:
		local1[2] = local10
		System.Single angle = this.angle

		if (_items2 == 0)
            goto INSN_1820869EA
        endif

		if (_items2 == 0)
            goto INSN_182086A8B
        endif

		INSN_1820869EA:
		local1[3] = _items2

		System.String string = System.String.Format("[{0}] {1} - {2} ang:{3}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_182086A2B:

		INSN_182086A4B:

		INSN_182086A6B:

		INSN_182086A8B:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Square
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Triangle> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/Triangle>()

		list..ctor()
		this.triangleList = list

		base..ctor()
		return


