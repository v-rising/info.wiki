Type: Tetra


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> list = new System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex>()

		list..ctor()
		this.vertexList = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Void .ctor(MagicaCloth.MeshUtility/TetraVertex a, MagicaCloth.MeshUtility/TetraVertex b, MagicaCloth.MeshUtility/TetraVertex c, MagicaCloth.MeshUtility/TetraVertex d)
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> list = new System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex>()

		list..ctor()
		this.vertexList = list

		base..ctor()
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList = this.vertexList

		vertexList.Add(a) //(T item)
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList2 = this.vertexList

		vertexList2.Add(b) //(T item)
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList3 = this.vertexList

		vertexList3.Add(c) //(T item)
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList4 = this.vertexList

		vertexList4.Add()

		this.CalcSize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.UInt64 GetTetraHash()
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList = this.vertexList

		if ( <= 0)
		    ulong local2 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = vertexList._items
		T local4 = _items[0]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList2 = this.vertexList
		  = .

		if ( > 1)
            goto INSN_183BFBC1B
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFBC1B:
		T[] _items2 = vertexList2._items
		T local8 = _items2[1]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList3 = this.vertexList
		  = .

		if ( > 2)
            goto INSN_183BFBC41
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFBC41:
		T[] _items3 = vertexList3._items
		T local12 = _items3[2]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList4 = this.vertexList
		  = .

		if ( > 3)
            goto INSN_183BFBC67
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFBC67:
		T[] _items4 = vertexList4._items
		T local16 = _items4[3]
		  = .

		System.UInt64 uInt64 = MagicaCloth.DataUtility.PackQuater()
		return uInt64
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Void CalcCircumcircle()
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList = this.vertexList

		if ( <= 0)
		    ulong local2 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = vertexList._items
		T local4 = _items[0]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList2 = this.vertexList
		  = .

		if ( > 1)
            goto INSN_183BFA0C0
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFA0C0:
		T[] _items2 = vertexList2._items
		T local8 = _items2[1]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList3 = this.vertexList
		  = .

		if ( > 2)
            goto INSN_183BFA0FB
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFA0FB:
		T[] _items3 = vertexList3._items
		T local12 = _items3[2]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList4 = this.vertexList
		  = .

		if ( > 3)
            goto INSN_183BFA136
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFA136:
		T[] _items4 = vertexList4._items
		T local16 = _items4[3]
		  = .

		System.Single single = Unity.Mathematics.math.determinant(local14) //(float4x4 m)

		System.Single single2 = Unity.Mathematics.math.determinant(local14) //(float4x4 m)

		System.Single single3 = Unity.Mathematics.math.determinant(local14) //(float4x4 m)

		System.Single single4 = Unity.Mathematics.math.determinant(local14) //(float4x4 m)

		System.Single single5 = Unity.Mathematics.math.determinant(local14) //(float4x4 m)
		System.Single local42 = single * 2
		System.Single local44 = single * 4
		local42 = single2
		this.circumCenter.z = _items4
		this.circumRadius = single3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Boolean IntersectCircumcircle(UnityEngine.Vector3 pos)
		System.Single single = this.circumCenter.z
		System.Single single2 = pos.z

		System.Single single3 = UnityEngine.Vector3.Distance()
		System.Single circumRadius = this.circumRadius
		return single2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Boolean CheckSame(MagicaCloth.MeshUtility/Tetra tri)
		System.Single single = tri.circumCenter.z
		System.Single single2 = this.circumCenter.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean != False)

		    if (boolean == False)
		        return True
		    endif
            
		    ulong local7 = 0
		    return local7
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Boolean ContainsPoint(MagicaCloth.MeshUtility/TetraVertex p1)
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList = this.vertexList

		System.Boolean boolean = vertexList.Contains(p1) //(T item)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Boolean ContainsPoint(MagicaCloth.MeshUtility/TetraVertex p1, MagicaCloth.MeshUtility/TetraVertex p2, MagicaCloth.MeshUtility/TetraVertex p3, MagicaCloth.MeshUtility/TetraVertex p4)
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList = this.vertexList

		System.Boolean boolean = vertexList.Contains(p1) //(T item)

		if (boolean == False)
		    System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList2 = this.vertexList

		    System.Boolean boolean2 = vertexList2.Contains(p2) //(T item)

		    if (boolean2 == False)
		        System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList3 = this.vertexList

		        System.Boolean boolean3 = vertexList3.Contains(p3) //(T item)

		        if (boolean3 == False)
		            System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList4 = this.vertexList

		            System.Boolean boolean4 = vertexList4.Contains()
		            return boolean4
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Void CalcSize()
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList = this.vertexList

		if ( <= 0)
		    ulong local2 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = vertexList._items
		T local4 = _items[0]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList2 = this.vertexList
		  = .

		if ( > 1)
            goto INSN_183BFB265
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFB265:
		T[] _items2 = vertexList2._items
		T local8 = _items2[1]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList3 = this.vertexList
		  = .

		if ( > 2)
            goto INSN_183BFB2A4
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFB2A4:
		T[] _items3 = vertexList3._items
		T local12 = _items3[2]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList4 = this.vertexList
		  = .

		if ( > 3)
            goto INSN_183BFB2E1
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFB2E1:
		T[] _items4 = vertexList4._items
		T local16 = _items4[3]
		  = .
		this.tetraCenter.z = _items4

		System.Single single = UnityEngine.Vector3.Distance()

		System.Single single2 = UnityEngine.Vector3.Distance()

		System.Single single3 = UnityEngine.Vector3.Distance()
		System.Single single4 = this.tetraCenter.z

		System.Single single5 = UnityEngine.Vector3.Distance()
		single5 = single

		System.Single single6 = UnityEngine.Mathf.Max(single5, single2) //(Single a, Single b)
		single2 = single6
		single6 = single3
		single2 = single5

		System.Single single7 = UnityEngine.Mathf.Max(single6, single2) //(Single a, Single b)
		single2 = single7
		single7 = single2

		System.Single single8 = UnityEngine.Mathf.Max(single7, single2) //(Single a, Single b)
		this.tetraSize = single8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility/Tetra
	System.Boolean Verification()
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList = this.vertexList
		ulong local2 = 0

		if ( <= local2)
		    ulong local3 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = vertexList._items
		T local5 = _items[0]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList2 = this.vertexList
		  = .

		if ( > 1)
            goto INSN_183BFBD91
        endif
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFBD91:
		T[] _items2 = vertexList2._items
		T local9 = _items2[1]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList3 = this.vertexList
		  = .

		if ( > 2)
            goto INSN_183BFBDCC
        endif
		ulong local11 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFBDCC:
		T[] _items3 = vertexList3._items
		T local13 = _items3[2]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> vertexList4 = this.vertexList
		  = .

		if ( > 3)
            goto INSN_183BFBE07
        endif
		ulong local15 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_183BFBE07:
		T[] _items4 = vertexList4._items
		T local17 = _items4[3]
		  = .

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		System.Single magnitude = local17.magnitude

		local17.Normalize()
		  =  * .
		  = magnitude * .
		  =  * .
		System.Single tetraSize = this.tetraSize
		System.Single local25 = tetraSize * 0.2

		if (local25 > )
            goto INSN_183BFBF3F
        endif
		return True

		INSN_183BFBF3F:
		throw new System.NullReferenceException()


