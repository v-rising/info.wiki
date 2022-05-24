Type: Utility


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.UInt32 PackPair(System.Int32 v0, System.Int32 v1)
		return v1
		v1 = v0
		return v1



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Void UnpackPair(System.UInt32 pack, System.Int32& v0, System.Int32& v1)
		v0.m_value = pack
		v1.m_value = pack
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.UInt64 PackTriple(System.Int32 v0, System.Int32 v1, System.Int32 v2)
		System.Collections.Generic.List`1<System.UInt64> list = new System.Collections.Generic.List`1<System.UInt64>()

		list..ctor()

		list.Add(v0) //(T item)
		v0 = v1

		list.Add(v0) //(T item)
		v0 = v2

		list.Add(v0) //(T item)

		list.Sort()
		System.Int32 _size = list._size

		if (_size == 0)
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = list._items
		T local8 = _items[0]

		if (_size > 1)
            goto INSN_181A904D1
        endif
		ulong local9 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list._items
		System.Int32 _size2 = list._size

		INSN_181A904D1:
		T local12 = _items2[1]

		if (_size2 > 2)
            goto INSN_181A904E5
        endif
		ulong local13 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_181A904E5:
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Void UnpackTriple(System.UInt64 pack, System.Int32& v0, System.Int32& v1, System.Int32& v2)
		v0.m_value = pack
		v1.m_value = pack
		v2.m_value = pack
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.UInt64 PackQuater(System.Int32 v0, System.Int32 v1, System.Int32 v2, System.Int32 v3)
		System.Collections.Generic.List`1<System.UInt64> list = new System.Collections.Generic.List`1<System.UInt64>()

		list..ctor()

		list.Add(v0) //(T item)
		v0 = v1

		list.Add(v0) //(T item)
		v0 = v2

		list.Add(v0) //(T item)
		v0 = v3

		list.Add(v0) //(T item)

		list.Sort()
		System.Int32 _size = list._size

		if (_size == 0)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		endif
        
		T[] _items = list._items
		T local9 = _items[0]

		if (_size > 1)
            goto INSN_181A9035C
        endif
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list._items
		System.Int32 _size2 = list._size

		INSN_181A9035C:
		T local13 = _items2[1]

		if (_size2 > 2)
            goto INSN_181A90373
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = list._items
		System.Int32 _size3 = list._size

		INSN_181A90373:
		T local17 = _items3[2]

		if (_size3 > 3)
            goto INSN_181A90387
        endif
		ulong local18 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_181A90387:
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Void UnpackQuater(System.UInt64 pack, System.Int32& v0, System.Int32& v1, System.Int32& v2, System.Int32& v3)
		v0.m_value = pack
		v1.m_value = pack
		v2.m_value = pack
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.UInt32 Pack16(System.Int32 hi, System.Int32 low)
		return low



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Int32 Unpack16Hi(System.UInt32 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Int32 Unpack16Low(System.UInt32 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.UInt64 Pack32(System.Int32 hi, System.Int32 low)
		hi = low
		return hi



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Int32 Unpack32Hi(System.UInt64 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Int32 Unpack32Low(System.UInt64 pack)
		return pack



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Void CalcFinalDataWorldPositionNormalTangent(MagicaReductionMesh.FinalData final, System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector4>& wtanList)
		ulong local4 = 0
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		wposList._items = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		wnorList._items = list2
		System.Collections.Generic.List`1<UnityEngine.Vector4> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector4>()

		list3..ctor()
		wtanList._items = list3

		System.Int32 vertexCount = final.VertexCount

		if (vertexCount != 0)

		    System.Int32 boneCount = final.BoneCount

		    if (boneCount != 0)

		        System.Int32 vertexCount2 = final.VertexCount

		        System.Boolean isSkinning = final.IsSkinning

		        if (isSkinning == False)
                    goto INSN_181A8FBDC
                endif
		        System.Int64 local16 = 4
		        System.Single[] local17 = new System.Single[4]
		        System.Int64 local18 = 4
		        System.Int32[] local19 = new System.Int32[4]
		        ulong local20 = 0

		        if (vertexCount2 > 0)
		            ulong local22 = 0
		            System.Int64 local23 = 32
		            ulong local24 = 0

		            UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		            UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		            System.Single single = zero2.z

		            UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		            System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights = final.boneWeights
		            System.Single single2 = zero3.z
		            ulong local35 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = boneWeights._items
		            T t = _items[local22]

		            [instruction error - managed method being called is null]
		            local17[0] = t
		            System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights2 = final.boneWeights
		            ulong local40 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items2 = boneWeights2._items
		            T t2 = _items2[local22]

		            [instruction error - managed method being called is null]
		            local17[0] = t2
		            System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights3 = final.boneWeights
		            ulong local45 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items3 = boneWeights3._items
		            T t3 = _items3[local22]

		            [instruction error - managed method being called is null]
		            local17[1] = t3
		            System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights4 = final.boneWeights
		            ulong local50 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items4 = boneWeights4._items
		            T t4 = _items4[local22]

		            [instruction error - managed method being called is null]
		            local17[1] = t4
		            System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights5 = final.boneWeights
		            ulong local55 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items5 = boneWeights5._items
		            T t5 = _items5[local22]

		            [instruction error - managed method being called is null]
		            local19[0] = _items5
		            System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights6 = final.boneWeights
		            ulong local60 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items6 = boneWeights6._items
		            T t6 = _items6[local22]

		            [instruction error - managed method being called is null]
		            local19[0] = _items6
		            System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights7 = final.boneWeights
		            ulong local65 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items7 = boneWeights7._items
		            T t7 = _items7[local22]

		            [instruction error - managed method being called is null]
		            local19[1] = _items7
		            System.Collections.Generic.List`1<UnityEngine.BoneWeight> boneWeights8 = final.boneWeights
		            ulong local70 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items8 = boneWeights8._items
		            ulong local72 = 0
		            T t8 = _items8[local22]

		            System.Int32 boneIndex3 = .boneIndex3
		            local19[1] = boneIndex3
		            ulong local75 = 0
		            System.Single single3 = local17[local75]

		            if (single3 > local24)
		                System.Collections.Generic.List`1<UnityEngine.Transform> bones = final.bones
		                System.Int32 int32 = local19[local75]
		                System.Collections.Generic.List`1<UnityEngine.Matrix4x4> bindPoses = final.bindPoses
		                ulong local80 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items9 = bindPoses._items
		                System.Collections.Generic.List`1<UnityEngine.Vector3> vertices = final.vertices
		                T t9 = _items9[int32]
		                ulong local84 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                UnityEngine.Transform item = local84.Item
		                  = item.
		                  = item.

		                UnityEngine.Transform item2 = local84.Item
		                  = item2.
		                System.Collections.Generic.List`1<UnityEngine.Matrix4x4> bindPoses2 = final.bindPoses
		                ulong local91 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items10 = bindPoses2._items
		                System.Collections.Generic.List`1<UnityEngine.Vector3> normals = final.normals
		                T t10 = _items10[int32]
		                ulong local95 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                UnityEngine.Transform item3 = local95.Item
		                  = item3.
		                  = item3.

		                UnityEngine.Transform item4 = local95.Item
		                  = item4.

		                UnityEngine.Vector3 normalized = local95.normalized
		                System.Single single4 = normalized.z
		                System.Collections.Generic.List`1<UnityEngine.Matrix4x4> bindPoses3 = final.bindPoses
		                ulong local105 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items11 = bindPoses3._items
		                T t11 = _items11[int32]
		                System.Collections.Generic.List`1<UnityEngine.Vector4> tangents = final.tangents
		                ulong local109 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                UnityEngine.Vector3 vector3 = UnityEngine.Vector4.op_Implicit(local109) //(Vector4 v)

		                UnityEngine.Vector3 vector32 = local109.MultiplyVector(local4) //(Vector3 vector)
		                System.Single single5 = vector32.z

		                UnityEngine.Vector3 vector33 = single5.TransformVector(local4) //(Vector3 vector)
		                System.Single single6 = vector33.z

		                UnityEngine.Vector3 normalized2 = single5.normalized
		                System.Single single7 = normalized2.z
		            endif
                    
		            local75 += 1

		            .Add(local72) //(T item)

		            .Add(single) //(T item)
		            System.Collections.Generic.List`1<UnityEngine.Vector4> tangents2 = final.tangents
		            ulong local125 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            ulong local127 = 0

		            [instruction error - managed method being called is null]

		            .Add(single) //(T item)
		            local23 += 16
		             += 1
		            local20 += 1
		        endif
                
		        return

		        INSN_181A8FBDC:
		        System.Collections.Generic.List`1<UnityEngine.Transform> bones2 = final.bones

		        if ( > 0)
                    goto INSN_181A8FBF6
                endif
		        ulong local129 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_181A8FBF6:
		        T[] _items12 = bones2._items
		        ulong local131 = 0
		        T local132 = _items12[0]

		        if (wposList <= 0)
                    goto INSN_181A8FB9A
                endif
		        ulong local133 = 0
		        System.Int64 local134 = 32
		        ulong local135 = 0
		        System.Collections.Generic.List`1<UnityEngine.Vector3> vertices2 = final.vertices
		        ulong local137 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        UnityEngine.Vector3 vector34 = local137.TransformPoint()

		        .Add(local132) //(T item)
		        System.Collections.Generic.List`1<UnityEngine.Vector3> normals2 = final.normals
		        ulong local143 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        local143.Add()
		        ulong local146 = 0

		        local143.Normalize()

		        .Add(local146) //(T item)
		        System.Collections.Generic.List`1<UnityEngine.Vector4> tangents3 = final.tangents
		        ulong local148 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        UnityEngine.Vector3 vector35 = UnityEngine.Vector4.op_Implicit(local148) //(Vector4 v)

		        UnityEngine.Vector3 vector36 = local148.TransformDirection()
		        ulong local155 = 0

		        local148.Normalize()
		        System.Collections.Generic.List`1<UnityEngine.Vector4> tangents4 = final.tangents
		        ulong local158 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        ulong local160 = 0

		        [instruction error - managed method being called is null]

		        .Add(local155) //(T item)
		        local131 += 1
		        local134 += 16
		        local133 += 1
		        local135 += 12
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Void CalcFinalDataChildWorldPositionNormalTangent(MagicaReductionMesh.FinalData final, System.Int32 meshIndex, System.Collections.Generic.List`1<UnityEngine.Vector3> sposList, System.Collections.Generic.List`1<UnityEngine.Vector3> snorList, System.Collections.Generic.List`1<UnityEngine.Vector4> stanList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector4>& wtanList)
		ulong local8 = 0
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		list. = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		list2. = list2
		System.Collections.Generic.List`1<UnityEngine.Vector4> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector4>()

		list3..ctor()
		list3. = list3
		System.Collections.Generic.List`1<UnityEngine.Quaternion> list4 = new System.Collections.Generic.List`1<UnityEngine.Quaternion>()

		list4..ctor()
		ulong local13 = 0
		ulong local14 = 0
		System.Int64 local15 = 32
		ulong local16 = 0

		while (local13 < )
		    ulong local17 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    ulong local19 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    UnityEngine.Vector3 vector3 = UnityEngine.Vector4.op_Implicit(local19) //(Vector4 v)

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    list4.Add()
		    local14 += 1
		    local15 += 16
		    local13 = local14
		    local16 += 12
		endwhile
        
		ulong local25 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local14.
		System.Int64 local26 = 4
		System.Single[] local27 = new System.Single[4]
		System.Int64 local28 = 4
		System.Int32[] local29 = new System.Int32[4]
		ulong local30 = 0
		ulong local31 = 0
		ulong local34 = 0

		System.Int32 vertexCount = .VertexCount

		if (local31 >= vertexCount)
            goto INSN_181A8EF56
        endif

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single2 = zero2.z

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		System.Single single3 = zero3.z
		ulong local46 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local31.

		[instruction error - managed method being called is null]
		local27[0] = constant34
		ulong local49 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local31.

		[instruction error - managed method being called is null]
		local27[0] = constant34
		ulong local52 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local31.

		[instruction error - managed method being called is null]
		local27[1] = constant34
		ulong local55 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local31.

		[instruction error - managed method being called is null]
		local27[1] = constant34
		ulong local58 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local31.

		[instruction error - managed method being called is null]
		local29[0] = single3
		ulong local61 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local31.

		[instruction error - managed method being called is null]
		local29[0] = single3
		ulong local64 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local31.

		[instruction error - managed method being called is null]
		local29[1] = single3
		ulong local67 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local31.
		ulong local68 = 0

		System.Int32 boneIndex3 = .boneIndex3
		local29[1] = boneIndex3
		ulong local71 = 0
		System.Single single4 = local27[local71]

		if (single4 <= local34)
            goto INSN_181A8EE5A
        endif
		System.Int32 int32 = local29[local71]
		ulong local74 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		local74 += local74
		  = list4.
		ulong local76 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list4._items
		T t = _items[int32]
		ulong local79 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		local79.Add(local68) //(T )

		local79.Add(local79, local68) //(T )
		ulong local83 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list4._items
		T local85 = _items2[9]
		ulong local86 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = .
		T t2 = _items2[int32]
		ulong local88 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = .

		local88.Add(local68) //(T )

		local88.Add(local88, local68) //(T )

		UnityEngine.Vector3 normalized = local88.normalized
		System.Single single5 = normalized.z
		  = single5.
		ulong local94 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = .
		ulong local95 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = int32.

		UnityEngine.Vector3 vector32 = UnityEngine.Vector4.op_Implicit(local95) //(Vector4 v)

		UnityEngine.Vector3 vector33 = local95.MultiplyVector(local8) //(Vector3 vector)
		System.Single single6 = vector33.z

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		System.Single single7 = vector34.z

		UnityEngine.Vector3 normalized2 = single6.normalized
		System.Single single8 = normalized2.z

		INSN_181A8EE5A:
		local71 += 1

		.Add(local8) //(T item)

		.Add(single5) //(T item)
		ulong local109 = 0

		[instruction error - managed method being called is null]

		.Add(single5) //(T item)
		local30 += 1
		 += 32

		INSN_181A8EF56:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	static System.Void CalcLocalPositionNormalTangent(UnityEngine.Transform root, System.Collections.Generic.List`1<UnityEngine.Vector3> wposList, System.Collections.Generic.List`1<UnityEngine.Vector3> wnorList, System.Collections.Generic.List`1<UnityEngine.Vector4> wtanList)
		ulong local4 = 0
		System.Int32 _size = wposList._size

		if (local4 < _size)
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    UnityEngine.Vector3 vector3 = local6.InverseTransformPoint()

		    wposList.set_Item()
		    local4 += 1
		    local4 += 12
		endif
        
		System.Int32 _size2 = wnorList._size

		if (local4 >= _size2)
            goto INSN_181A900C5
        endif
		ulong local12 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		UnityEngine.Vector3 vector32 = local12.InverseTransformDirection()

		wnorList.set_Item()
		local4 += 1
		local4 += 12

		INSN_181A900C5:
		System.Int64 local17 = 32
		System.Int32 _size3 = wtanList._size

		if (local4 >= _size3)
            goto INSN_181A901C5
        endif
		ulong local19 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = wtanList._items
		ulong local21 = 0
		 local22 = _items[local17]

		UnityEngine.Vector3 vector33 = UnityEngine.Vector4.op_Implicit(local19) //(Vector4 v)
		ulong local25 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = wtanList._items
		 local27 = _items2[local17]

		UnityEngine.Vector3 vector34 = local25.InverseTransformDirection()
		ulong local31 = 0

		[instruction error - managed method being called is null]

		wtanList.set_Item(local4, local21) //(Int32 index, T value)
		local4 += 1
		local17 += 16

		INSN_181A901C5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.Utility
	System.Void .ctor()

		base..ctor()
		return


