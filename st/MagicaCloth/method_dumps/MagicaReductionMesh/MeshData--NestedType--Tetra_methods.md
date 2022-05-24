Type: Tetra


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex>()

		list..ctor()
		this.shareVertexList = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Void .ctor(MagicaReductionMesh.MeshData/ShareVertex a, MagicaReductionMesh.MeshData/ShareVertex b, MagicaReductionMesh.MeshData/ShareVertex c, MagicaReductionMesh.MeshData/ShareVertex d)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> list = new System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex>()

		list..ctor()
		this.shareVertexList = list

		base..ctor()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		shareVertexList.Add(a) //(T item)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList

		shareVertexList2.Add(b) //(T item)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList

		shareVertexList3.Add(c) //(T item)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList

		shareVertexList4.Add()

		this.CalcSize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.UInt64 GetTetraHash()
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
            goto INSN_18208865B
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18208865B:
		T[] _items2 = shareVertexList2._items
		T local8 = _items2[1]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		  = .

		if ( > 2)
            goto INSN_182088681
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182088681:
		T[] _items3 = shareVertexList3._items
		T local12 = _items3[2]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		  = .

		if ( > 3)
            goto INSN_1820886A7
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1820886A7:
		T[] _items4 = shareVertexList4._items
		T local16 = _items4[3]
		  = .

		System.UInt64 uInt64 = MagicaReductionMesh.Utility.PackQuater()
		return uInt64
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Void CalcCircumcircle()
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
            goto INSN_1820874D0
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1820874D0:
		T[] _items2 = shareVertexList2._items
		T local8 = _items2[1]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		  = .

		if ( > 2)
            goto INSN_18208750B
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_18208750B:
		T[] _items3 = shareVertexList3._items
		T local12 = _items3[2]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		  = .

		if ( > 3)
            goto INSN_182087546
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182087546:
		T[] _items4 = shareVertexList4._items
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

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Boolean IntersectCircumcircle(UnityEngine.Vector3 pos)
		System.Single single = this.circumCenter.z
		System.Single single2 = pos.z

		System.Single single3 = UnityEngine.Vector3.Distance()
		System.Single circumRadius = this.circumRadius
		return single2



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Boolean CheckSame(MagicaReductionMesh.MeshData/Tetra tri)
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

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Boolean ContainsPoint(MagicaReductionMesh.MeshData/ShareVertex p1)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		System.Boolean boolean = shareVertexList.Contains(p1) //(T item)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Boolean ContainsPoint(MagicaReductionMesh.MeshData/ShareVertex p1, MagicaReductionMesh.MeshData/ShareVertex p2, MagicaReductionMesh.MeshData/ShareVertex p3, MagicaReductionMesh.MeshData/ShareVertex p4)
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList

		System.Boolean boolean = shareVertexList.Contains(p1) //(T item)

		if (boolean == False)
		    System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList

		    System.Boolean boolean2 = shareVertexList2.Contains(p2) //(T item)

		    if (boolean2 == False)
		        System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList

		        System.Boolean boolean3 = shareVertexList3.Contains(p3) //(T item)

		        if (boolean3 == False)
		            System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList

		            System.Boolean boolean4 = shareVertexList4.Contains()
		            return boolean4
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Void CalcSize()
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
            goto INSN_1820880B5
        endif
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1820880B5:
		T[] _items2 = shareVertexList2._items
		T local8 = _items2[1]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		  = .

		if ( > 2)
            goto INSN_1820880F4
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1820880F4:
		T[] _items3 = shareVertexList3._items
		T local12 = _items3[2]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		  = .

		if ( > 3)
            goto INSN_182088131
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182088131:
		T[] _items4 = shareVertexList4._items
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

	Declaring Type: MagicaReductionMesh.MeshData/Tetra
	System.Boolean Verification()
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = this.shareVertexList
		ulong local2 = 0

		if ( <= local2)
		    ulong local3 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = shareVertexList._items
		T local5 = _items[0]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = this.shareVertexList
		  = .

		if ( > 1)
            goto INSN_182088B31
        endif
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182088B31:
		T[] _items2 = shareVertexList2._items
		T local9 = _items2[1]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList3 = this.shareVertexList
		  = .

		if ( > 2)
            goto INSN_182088B6C
        endif
		ulong local11 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182088B6C:
		T[] _items3 = shareVertexList3._items
		T local13 = _items3[2]
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList4 = this.shareVertexList
		  = .

		if ( > 3)
            goto INSN_182088BA7
        endif
		ulong local15 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182088BA7:
		T[] _items4 = shareVertexList4._items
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
            goto INSN_182088CDF
        endif
		return True

		INSN_182088CDF:
		throw new System.NullReferenceException()


