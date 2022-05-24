Type: Triangle


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	System.Void GetEdge(System.UInt32& edge0, System.UInt32& edge1, System.UInt32& edge2)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		if ( <= 0)
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = shareVertexList._items
		T local7 = _items[0]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList
		  = .

		if ( > 1)
            goto INSN_182089958
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089958:
		T[] _items2 = shareVertexList2._items
		T local11 = _items2[1]
		  = .

		[instruction error - managed method being called is null]
		edge0.m_value = _items2
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList

		if ( > 1)
            goto INSN_182089993
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089993:
		T[] _items3 = shareVertexList3._items
		T local16 = _items3[1]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		  = .

		if ( > 2)
            goto INSN_1820899C1
        endif
		ulong local18 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1820899C1:
		T[] _items4 = shareVertexList4._items
		T local20 = _items4[2]
		  = .

		[instruction error - managed method being called is null]
		edge1.m_value = _items4
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList5 = this.shareVertexList

		if ( > 2)
            goto INSN_1820899F8
        endif
		ulong local23 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1820899F8:
		T[] _items5 = shareVertexList5._items
		T local25 = _items5[2]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList6 = this.shareVertexList
		  = .

		if ( > 0)
            goto INSN_182089A1E
        endif
		ulong local27 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089A1E:
		T[] _items6 = shareVertexList6._items
		T local29 = _items6[0]
		  = .

		[instruction error - managed method being called is null]
		edge2.m_value = _items6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	UnityEngine.Vector3 CalcTriangleNormal()
		ulong local1 = 0
		ulong local2 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local1.
		  = local2.
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local1.
		  = local3.
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local1.
		  = local4.
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local1.
		  = local5.

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 normalized = local5.normalized
		ulong local11 = 0
		System.Single single = normalized.z

		System.Single magnitude = local5.magnitude
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = single.
		  = local14.
		ulong local16 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local16.
		  = local11.
		ulong local18 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local18.
		  = local11.

		System.String string = System.String.Format("CalcTriangleNormal Invalid! ({0},{1},{2})", local15, local17, local19) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string) //(Object message)
		this. = string
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	System.Void Flip()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		if ( <= 1)
		    ulong local2 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = shareVertexList._items
		T local5 = _items[1]

		if ( > 2)
            goto INSN_182089839
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089839:
		T[] _items2 = shareVertexList._items
		T local8 = _items2[2]

		shareVertexList.set_Item()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList

		shareVertexList2.set_Item()
		System.Single single = this.wnor.z
		this.wnor.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	UnityEngine.Vector3 CalcTriangleTangent()
		ulong local1 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local1.
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local3.
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local5.
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local7.
		  = local7.
		ulong local8 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local8.
		  = local8.
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local9.
		  = local9.

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		if (local9 == 0)

		    UnityEngine.Debug.LogError("Calc tangent area = 0!") //(Object message)
		else
		      =  * .
		endif
        
		il2cppMethodInfo. = local6
		this. = local6
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	MagicaReductionMesh.MeshData/ShareVertex GetNonEdgeVertex(System.Int32 edgev0, System.Int32 edgev1)
		MagicaReductionMesh.MeshData/Triangle/<>c__DisplayClass9_0 enumeratorInstance = new MagicaReductionMesh.MeshData/Triangle/<>c__DisplayClass9_0()

		enumeratorInstance..ctor()
		enumeratorInstance.edgev0 = edgev0
		enumeratorInstance.edgev1 = edgev1
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		System.Predicate`1<MagicaReductionMesh.MeshData/ShareVertex> predicate = new System.Predicate`1<MagicaReductionMesh.MeshData/ShareVertex>()

		predicate..ctor(enumeratorInstance, {'<GetNonEdgeVertex>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		MagicaReductionMesh.MeshData/ShareVertex shareVertex = shareVertexList.Find(predicate) //(Predicate`1 match)
		return shareVertex
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	System.UInt64 GetTriangleHash()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		if ( <= 0)
		    ulong local2 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = shareVertexList._items
		T local4 = _items[0]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList
		  = .

		if ( > 1)
            goto INSN_182089CF3
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089CF3:
		T[] _items2 = shareVertexList2._items
		T local8 = _items2[1]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		  = .

		if ( > 2)
            goto INSN_182089D19
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089D19:
		T[] _items3 = shareVertexList3._items
		T local12 = _items3[2]
		  = .

		System.UInt64 uInt64 = MagicaReductionMesh.Utility.PackTriple()
		return uInt64
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	static System.Single GetTriangleArea(MagicaReductionMesh.MeshData/ShareVertex sv0, MagicaReductionMesh.MeshData/ShareVertex sv1, MagicaReductionMesh.MeshData/ShareVertex sv2)

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		System.Single magnitude = sv0.magnitude
		return magnitude
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	System.String ToString()
		System.Object[] local1 = new System.Object[4]
		System.Int32 tindex = this.tindex

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_182089F99
            endif
		endif
        
		local1[0] = local1
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		if ( > 0)
            goto INSN_182089E23
        endif
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089E23:
		T[] _items = shareVertexList._items
		T local6 = _items[0]
		  = .

		if (_items == 0)
            goto INSN_182089E6C
        endif

		if (_items == 0)
            goto INSN_182089FB9
        endif

		INSN_182089E6C:
		local1[1] = _items
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList

		if ( > 1)
            goto INSN_182089E9F
        endif
		ulong local8 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089E9F:
		T[] _items2 = shareVertexList2._items
		T local10 = _items2[1]
		  = .

		if (_items2 == 0)
            goto INSN_182089EE8
        endif

		if (_items2 == 0)
            goto INSN_182089FD9
        endif

		INSN_182089EE8:
		local1[2] = _items2
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList

		if ( > 2)
            goto INSN_182089F1B
        endif
		ulong local12 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182089F1B:
		T[] _items3 = shareVertexList3._items
		T local14 = _items3[2]
		  = .

		if (_items3 == 0)
            goto INSN_182089F60
        endif

		if (_items3 == 0)
            goto INSN_182089FF9
        endif

		INSN_182089F60:
		local1[3] = _items3

		System.String string = System.String.Format("<{0}>({1},{2},{3})", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_182089F99:

		INSN_182089FB9:

		INSN_182089FD9:

		INSN_182089FF9:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Triangle
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex>()

		list..ctor()
		this.shareVertexList = list

		base..ctor()
		return


