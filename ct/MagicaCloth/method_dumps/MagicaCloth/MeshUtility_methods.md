Type: MeshUtility


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static UnityEngine.GameObject ReplaceSkinnedMeshRendererToMeshRenderer(UnityEngine.SkinnedMeshRenderer sren, System.Boolean replaceSkinnedMeshRenderer)

		UnityEngine.GameObject gameObject = sren.gameObject
		ulong local5 = 0

		sren.enabled = local5

		if (replaceSkinnedMeshRenderer == False)

		    System.String name = gameObject.name

		    System.String string = System.String.Concat(name, "[work mesh]") //(String str0, String str1)
		    UnityEngine.GameObject gameObject2 = new UnityEngine.GameObject()

		    gameObject2..ctor(string) //(String name)

		    UnityEngine.Transform transform = gameObject2.transform

		    UnityEngine.Transform transform2 = gameObject.transform

		    transform.parentInternal = transform2

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single = zero.z

		    transform.set_localPosition()

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    transform.set_localRotation()

		    UnityEngine.Vector3 one = UnityEngine.Vector3.one
		    System.Single single2 = one.z

		    transform.set_localScale()
		endif
        

		UnityEngine.MeshFilter meshFilter = gameObject.AddComponent<UnityEngine.MeshFilter>()

		UnityEngine.Mesh sharedMesh = sren.sharedMesh

		meshFilter.sharedMesh = sharedMesh

		UnityEngine.MeshRenderer meshRenderer = gameObject.AddComponent<UnityEngine.MeshRenderer>()

		UnityEngine.Material[] sharedMaterialArray = sren.GetSharedMaterialArray()

		meshRenderer.SetMaterialArray(sharedMaterialArray) //(Material[] m)

		UnityEngine.Rendering.LightProbeUsage lightProbeUsage = sren.lightProbeUsage
		System.Int32 local40 = lightProbeUsage.value__

		meshRenderer.set_lightProbeUsage()

		UnityEngine.Transform probeAnchor = sren.probeAnchor

		meshRenderer.probeAnchor = probeAnchor

		UnityEngine.Rendering.ReflectionProbeUsage reflectionProbeUsage = sren.reflectionProbeUsage
		System.Int32 local47 = reflectionProbeUsage.value__

		meshRenderer.set_reflectionProbeUsage()

		UnityEngine.Rendering.ShadowCastingMode shadowCastingMode = sren.shadowCastingMode
		System.Int32 local51 = shadowCastingMode.value__

		meshRenderer.set_shadowCastingMode()

		System.Boolean receiveShadows = sren.receiveShadows

		meshRenderer.receiveShadows = receiveShadows

		UnityEngine.MotionVectorGenerationMode motionVectorGenerationMode = sren.motionVectorGenerationMode
		System.Int32 local58 = motionVectorGenerationMode.value__

		meshRenderer.set_motionVectorGenerationMode()

		System.Boolean allowOcclusionWhenDynamic = sren.allowOcclusionWhenDynamic

		meshRenderer.allowOcclusionWhenDynamic = allowOcclusionWhenDynamic

		if (replaceSkinnedMeshRenderer == False)
            goto INSN_1836C1EC6
        endif

		UnityEngine.Object.Destroy(sren) //(Object obj)

		INSN_1836C1EC6:
		return gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Boolean CalcMeshWorldPositionNormalTangent(MagicaCloth.MeshData meshData, System.Collections.Generic.List`1<UnityEngine.Transform> boneList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wtanList)
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		wposList._items = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		wnorList._items = list2
		System.Collections.Generic.List`1<UnityEngine.Vector3> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list3..ctor()
		list3. = list3
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(meshData, local9) //(Object x, Object y)

		if (boolean == False)

		    if (boneList != 0)

		        if (meshData.isSkinning != boolean)
		            System.Single[] local11 = new System.Single[4]
		            System.Int32[] local12 = new System.Int32[4]
		            ulong local13 = 0

		            if (local13 >= meshData.vertexCount)
                        goto INSN_1836BF50C
                    endif

		            UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		            System.Single single = zero.z

		            UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		            System.Single single2 = zero2.z

		            UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		            System.UInt32[] vertexInfoList = meshData.vertexInfoList
		            System.Single single3 = zero3.z
		            System.UInt32 uInt32 = vertexInfoList[local13]

		            System.Int32 int32 = MagicaCloth.DataUtility.Unpack4_28Hi(uInt32) //(UInt32 pack)

		            System.Int32 int322 = MagicaCloth.DataUtility.Unpack4_28Low(uInt32) //(UInt32 pack)
		            MagicaCloth.MeshData/VertexWeight[] vertexWeightList = meshData.vertexWeightList
		            System.Int64 local30 = int322 * 44
		            MagicaCloth.MeshData/VertexWeight local31 = vertexWeightList[local30]
		            MagicaCloth.MeshData/VertexWeight local32 = vertexWeightList[local30]
		            MagicaCloth.MeshData/VertexWeight local33 = vertexWeightList[local30]

		            UnityEngine.Transform item = boneList.Item
		              = item.
		              = local33 * .

		            UnityEngine.Transform item2 = boneList.Item
		              = item2.
		              =  * .

		            UnityEngine.Transform item3 = boneList.Item
		              = item3.
		              =  * .
		            int322 += 1

		            .Add(local32) //(T item)

		            .Add(local32) //(T item)

		            .Add(local32) //(T item)
		            local13 += 1
		        endif
                

		        if ( > 0)
                    goto INSN_1836BF392
                endif
		        ulong local40 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_1836BF392:
		        T[] _items = boneList._items
		        ulong local42 = 0
		        T local43 = _items[0]

		        if (local42 >= meshData.vertexCount)
                    goto INSN_1836BF50C
                endif
		        MagicaCloth.MeshData/VertexWeight[] vertexWeightList2 = meshData.vertexWeightList
		        System.Int64 local45 = local42 * 44
		        MagicaCloth.MeshData/VertexWeight local46 = vertexWeightList2[local45]
		        MagicaCloth.MeshData/VertexWeight local47 = vertexWeightList2[local45]
		        MagicaCloth.MeshData/VertexWeight local48 = vertexWeightList2[local45]

		        UnityEngine.Vector3 vector3 = local45.TransformPoint()
		        System.Single single4 = vector3.z

		        UnityEngine.Vector3 vector32 = local45.TransformDirection()
		        System.Single single5 = vector32.z

		        UnityEngine.Vector3 vector33 = local45.TransformDirection()
		        System.Single single6 = vector33.z

		        .Add()

		        .Add()

		        .Add()
		        local42 += 1

		        INSN_1836BF50C:
		        return True
		    endif
            
		    ulong local58 = 0
		    return local58
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Boolean CalcMeshWorldPositionNormalTangent(UnityEngine.Renderer ren, UnityEngine.Mesh mesh, System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wtanList)
		ulong local5 = 0
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		wposList._items = list
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		wnorList._items = list2
		System.Collections.Generic.List`1<UnityEngine.Vector3> list3 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list3..ctor()
		list3. = list3
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(ren, local10) //(Object x, Object y)

		if (boolean == False)
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(mesh, local13) //(Object x, Object y)

		    if (boolean2 == False)

		        System.Int32 vertexCount = mesh.vertexCount

		        UnityEngine.Vector3[] vertices = mesh.vertices

		        UnityEngine.Vector3[] normals = mesh.normals
		        ulong local21 = 0

		        if (normals == 0)
		        else
		        endif
                

		        UnityEngine.Vector4[] tangents = mesh.tangents

		        if (tangents != 0)
                    goto INSN_1836BE2C7
                endif

		        INSN_1836BE2C7:

		        if (ren == 0)
                    goto INSN_1836BE56F
                endif
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local25 = 0

		        if (ren == 0)
                    goto INSN_1836BE56F
                endif

		        UnityEngine.Transform transform = ren.transform

		        if ( <= 0)
                    goto INSN_1836BE522
                endif
		        System.Int32 0 = 0

		        UnityEngine.Vector3 vector3 = ren.TransformPoint()
		        System.Single single = vector3.z

		        .Add()

		        UnityEngine.Vector3 vector32 = .TransformDirection()
		        System.Single single2 = vector32.z

		        .Normalize()

		        .Add()

		        if ( != 0)
		            System.Int32 2 = 2
		             += 2

		            UnityEngine.Vector3 vector33 = UnityEngine.Vector4.op_Implicit()

		            UnityEngine.Vector3 vector34 = .TransformDirection()
		            ulong local40 = 0

		            .Normalize()

		            .Add(local40) //(T item)
		        endif
                
		        local21 += 1
		    endwhile
            
		    goto INSN_1836BEE61
            
		    System.Int64 local42 = 1
		    return local42

		    INSN_1836BE56F:

		    if (local42 == 0)
                goto INSN_1836BE522
            endif

		    UnityEngine.Transform[] bones = local42.bones

		    UnityEngine.Matrix4x4[] bindposes = local21.bindposes

		    [instruction error - managed method being called is null]
		    System.Int64 local48 = 4
		    System.Single[] local49 = new System.Single[4]
		    System.Int64 local50 = 4
		    System.Int32[] local51 = new System.Int32[4]
		    ulong local52 = 0

		    if ( <= local52)
                goto INSN_1836BE522
            endif
		    ulong local53 = 0

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single3 = zero.z

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single4 = zero2.z

		    UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		    System.Single single5 = zero3.z
		    local52 += 1
		    bindposes += local52

		    [instruction error - managed method being called is null]
		    local49[0] = 

		    [instruction error - managed method being called is null]
		    local49[0] = 

		    [instruction error - managed method being called is null]
		    local49[1] = 

		    [instruction error - managed method being called is null]
		    local49[1] = 

		    [instruction error - managed method being called is null]
		    local51[0] = bindposes

		    [instruction error - managed method being called is null]
		    local51[0] = bindposes

		    [instruction error - managed method being called is null]
		    local51[1] = bindposes

		    System.Int32 boneIndex3 = bindposes.boneIndex3
		    local51[1] = boneIndex3
		    ulong local72 = 0
		    System.Single single6 = local49[local72]

		    if (single6 <= local53)
                goto INSN_1836BEBBD
            endif
		    System.Int32 int32 = local51[local72]
		    System.Int32 0 = 0
		     += int32

		    bindposes.Add()
		      = local52.
		      = local52.

		    bindposes.Add()
		      = local52.
		     += int32

		    bindposes.Add()
		      = local52.
		      = local52.

		    bindposes.Add()
		      = local52.

		    UnityEngine.Vector3 normalized = bindposes.normalized
		    System.Single single7 = normalized.z

		    if ( == 0)
                goto INSN_1836BEBB1
            endif
		    local52 += 2
		    local52 += local52

		    UnityEngine.Vector3 vector35 = UnityEngine.Vector4.op_Implicit()
		     += int32

		    UnityEngine.Vector3 vector36 = bindposes.MultiplyVector()
		    System.Single single8 = vector36.z

		    UnityEngine.Vector3 vector37 = single8.TransformVector()
		    System.Single single9 = vector37.z

		    UnityEngine.Vector3 normalized2 = single8.normalized
		    System.Single single10 = normalized2.z

		    INSN_1836BEBB1:

		    INSN_1836BEBBD:
		    local72 += 1

		    .Add(local52) //(T item)

		    .Add(single7) //(T item)

		    if ( == 0)
                goto INSN_1836BEC79
            endif

		    .Add(single10) //(T item)

		    INSN_1836BEC79:
		    local52 += 1

		    if (local52 >= )
                goto INSN_1836BE522
            endif
		endif
        
		ulong local95 = 0
		return local95
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Boolean CalcMeshLocalNormalTangent(System.Collections.Generic.List`1<System.Int32> selectList, UnityEngine.Vector3[] vlist, UnityEngine.Vector2[] uvlist, System.Int32[] triangles, System.Collections.Generic.List`1<UnityEngine.Vector3>& lnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& ltanList)
		ulong local6 = 0
		System.Collections.Generic.List`1<UnityEngine.Vector3> list = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list..ctor()
		System.Collections.Generic.List`1<UnityEngine.Vector3> list2 = new System.Collections.Generic.List`1<UnityEngine.Vector3>()

		list2..ctor()
		System.Int32 length = vlist.Length
		ulong local11 = 0

		if (length > 0)

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single = zero.z

		    length.Add()

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single2 = zero2.z

		    length.Add()
		    local11 += 1
		endif
        
		ulong local18 = 0

		if ( <= 0)
            goto INSN_1836BDCC3
        endif
		ulong local19 = 0
		System.Int32 length2 = triangles.Length
		System.Int32 int32 = triangles[local19]
		System.Int32 1 = 1
		System.Int32 int322 = triangles[]
		local19 += 2
		System.Int32 length3 = vlist.Length
		System.Int32 int323 = triangles[local19]
		System.Int32 length4 = uvlist.Length
		UnityEngine.Vector2 vector2 = uvlist[int32]
		UnityEngine.Vector2 vector22 = uvlist[int322]
		UnityEngine.Vector2 vector23 = uvlist[int323]

		if (length4 == 0)
            goto INSN_1836BD692
        endif
		int32 = int322
		int32 = int323

		if (length4 == 0)
            goto INSN_1836BDC93
        endif

		if ( == 0)
            goto INSN_1836BDC93
        endif

		if (length4 == 0)
            goto INSN_1836BDC93
        endif

		INSN_1836BD692:

		System.Int32 item = length4.Item
		ulong local31 = 0
		  = item.

		UnityEngine.Vector3 normalized = length4.normalized
		ulong local34 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local34.

		local34.set_Item(int32, local31) //(Int32 index, T value)
		ulong local35 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		int32 = int322

		.set_Item(int32, local31) //(Int32 index, T value)
		ulong local36 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		int32 = int323

		.set_Item(int32, local31) //(Int32 index, T value)

		UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		System.Single single3 = zero3.z

		if (constant47 != 0)
            goto INSN_1836BDA40
        endif

		UnityEngine.Debug.LogError("area = 0!") //(Object message)

		INSN_1836BDA40:
		  = local18 * .
		  =  * .
		ulong local42 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE

		.set_Item(int32, local31) //(Int32 index, T value)
		ulong local43 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		int32 = int322

		.set_Item(int32, local31) //(Int32 index, T value)
		ulong local46 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		int32 = int323

		.set_Item(int32, local31) //(Int32 index, T value)

		INSN_1836BDC93:
		int32 += 1
		 += 3

		INSN_1836BDCC3:
		ulong local50 = 0

		if (length <= 0)
            goto INSN_1836BDF5F
        endif
		ulong local51 = 0
		ulong local52 = 0
		ulong local53 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local54 = 0

		UnityEngine.Vector3 zero4 = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality(local53, local54) //(Vector3 lhs, Vector3 rhs)

		if (boolean == False)
            goto INSN_1836BDE7E
        endif
		ulong local59 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local60 = 0

		UnityEngine.Vector3 zero5 = UnityEngine.Vector3.zero

		System.Boolean boolean2 = UnityEngine.Vector3.op_Inequality(local59, local60) //(Vector3 lhs, Vector3 rhs)

		if (boolean2 == False)
            goto INSN_1836BDE7E
        endif
		ulong local65 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local66 = 0

		UnityEngine.Vector3 normalized2 = local65.normalized
		System.Single single4 = normalized2.z

		.set_Item(local50, local66) //(Int32 index, T value)
		ulong local69 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local70 = 0

		UnityEngine.Vector3 normalized3 = local69.normalized

		INSN_1836BDE7E:

		local69.set_Item(local50, local70) //(Int32 index, T value)
		ulong local75 = 0

		[instruction error - managed method being called is null]
		ulong local77 = 0

		UnityEngine.Vector3 vector3 = UnityEngine.Vector4.op_Implicit(local69) //(Vector4 v)

		.set_Item(local50, local77) //(Int32 index, T value)
		local50 += 1
		local51 += 1
		local52 += 12

		INSN_1836BDF5F:
		System.Int64 local80 = 1
		return local80
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> GetTriangleToVertexLinkList(System.Int32 vcnt, System.Collections.Generic.List`1<System.Int32> lineList, System.Collections.Generic.List`1<System.Int32> triangleList)
		System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> list = new System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>>()

		list..ctor()
		ulong local4 = 0

		if (vcnt > 0)
		    System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		    hashSet..ctor()

		    list.Add(hashSet) //(T item)
		    local4 += 1
		endif
        

		if (lineList == 0)
            goto INSN_1836C132F
        endif
		System.Int32 _size = lineList._size

		if (_size <= 0)
            goto INSN_1836C132F
        endif
		_size -= .ctor

		if (_size <= 0)
            goto INSN_1836C132F
        endif
		System.Int64 local8 = 36
		System.Int32 _size2 = lineList._size
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Int32 _size3 = lineList._size
		T[] _items = lineList._items
		System.Int32 1 = 1
		 local13 = _items[local8]
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = lineList._items
		 local16 = _items2[local8]
		ulong local17 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items3 = list._items
		T t = _items3[local13]

		System.Boolean boolean = t.Add()
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items4 = list._items
		T t2 = _items4[local16]

		System.Boolean boolean2 = t2.Add()
		local4 += 2
		local4 += 1
		local8 += 8
		System.Int64 local25 = 36

		INSN_1836C132F:

		if (triangleList == 0)
            goto INSN_1836C14FF
        endif
		System.Int32 _size4 = triangleList._size

		if (_size4 <= 0)
            goto INSN_1836C14FF
        endif
		  = local27 * _size4
		 += constant30

		if (constant30 <= 0)
            goto INSN_1836C14FF
        endif
		System.Int64 local28 = 2
		System.Int32 _size5 = triangleList._size
		ulong local31 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Int32 _size6 = triangleList._size
		T[] _items5 = triangleList._items
		System.UInt32 local34 = local28 - 1
		 local35 = _items5[local25]
		ulong local36 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items6 = triangleList._items
		System.Int32 _size7 = triangleList._size
		 local39 = _items6[local25]
		ulong local40 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items7 = triangleList._items
		 local42 = _items7[local25]
		ulong local43 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items8 = list._items
		 local45 = _items8[local13]

		System.Boolean boolean3 = local45.Add()
		ulong local47 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items9 = list._items
		 local49 = _items9[local13]

		System.Boolean boolean4 = local49.Add()
		ulong local51 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items10 = list._items
		 local53 = _items10[local13]

		System.Boolean boolean5 = local53.Add()
		ulong local55 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items11 = list._items
		 local57 = _items11[local13]

		System.Boolean boolean6 = local57.Add()
		ulong local59 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items12 = list._items
		 local61 = _items12[local13]

		System.Boolean boolean7 = local61.Add()
		ulong local63 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items13 = list._items
		 local65 = _items13[local13]

		System.Boolean boolean8 = local65.Add()
		local28 += 3
		local4 += 1
		local25 += 12

		INSN_1836C14FF:
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> GetVertexLinkList(System.Int32 vcnt, System.Collections.Generic.HashSet`1<System.UInt32> lineSet)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>> list = new System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>>()

		list..ctor()

		if (vcnt > 0)
		    System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		    hashSet..ctor()

		    list.Add(hashSet) //(T item)
		    local4 += 1
		endif
        

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1836C1B81
        endif

		MagicaReductionMesh.Utility.UnpackPair(local3, local4, local4) //(UInt32 pack, Int32& v0, Int32& v1)
		ulong local11 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list._items
		T t = _items[local4]

		System.Boolean boolean2 = t.Add(local4) //(T item)
		ulong local15 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list._items
		T t2 = _items2[local4]

		System.Boolean boolean3 = t2.Add(local4) //(T item)

		INSN_1836C1B81:

		.Dispose()

		if (local19 != 0)
            goto INSN_1836C1BE3
        endif
		return list
		throw new System.NullReferenceException()

		INSN_1836C1BE3:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.Int32>> GetTriangleEdgePair(System.Collections.Generic.List`1<System.Int32> triangleList)
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.Int32>> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.Int32>>()

		dictionary..ctor()

		if (triangleList != 0)
		    System.Int32 _size = triangleList._size
		      = local3 * _size
		    ulong local4 = 0
		     += constant11

		    if (constant11 > 0)
		        System.Int64 local5 = 2
		        System.Int32 36 = 36
		        System.Int32 _size2 = triangleList._size
		        ulong local8 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        System.Int32 _size3 = triangleList._size
		        System.UInt32 local11 = local5 - 1
		        ulong local12 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = triangleList._items
		         local14 = _items[]
		        ulong local15 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = triangleList._items
		         local17 = _items2[]

		        MagicaCloth.MeshUtility.AddTriangleEdge()

		        MagicaCloth.MeshUtility.AddTriangleEdge()

		        MagicaCloth.MeshUtility.AddTriangleEdge()
		        local4 += 1
		        local5 += 3
		         += 12

		        if (local5 == )
		            return dictionary
		        endif
                
		        return dictionary
		    endif
            
		    return dictionary



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Void AddTriangleEdge(System.Int32 v0, System.Int32 v1, System.Int32 tindex, System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<System.Int32>> triangleEdgeDict)

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		if (local5 == 0)
		    System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		    list..ctor()
		    throw new System.NullReferenceException()
		else

		    System.Collections.Generic.List`1<System.Int32> item = triangleEdgeDict.Item
		endif
        

		item.Add(tindex) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Collections.Generic.List`1<System.UInt64> GetTrianglePackList(System.Collections.Generic.List`1<System.Int32> triangleList)
		System.Collections.Generic.List`1<System.UInt64> list = new System.Collections.Generic.List`1<System.UInt64>()

		list..ctor()

		if (triangleList != 0)
		    System.Int32 _size = triangleList._size

		    if (_size > 0)
		          = local3 * _size
		         += constant12

		        if (constant12 > 0)
		            ulong local4 = 0
		            System.Int64 local5 = 2
		            System.Int32 36 = 36
		            System.Int32 _size2 = triangleList._size
		            ulong local7 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            System.Int32 _size3 = triangleList._size
		            System.UInt32 local10 = local5 - 1
		            ulong local11 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = triangleList._items
		             local13 = _items[]
		            ulong local14 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items2 = triangleList._items
		             local16 = _items2[]

		            System.UInt64 uInt64 = MagicaCloth.DataUtility.PackTriple()

		            list.Add(uInt64) //(T item)
		            local5 += 3
		            local4 += 1
		             += 12
		        endif
                
		        return list
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Single ClosestPtBoneLine(UnityEngine.Vector3 pos, UnityEngine.Transform bone, System.Single lineWidth, UnityEngine.Vector3& d)

		UnityEngine.Vector3 position = pos.position
		System.Single single = position.z
		d.z = single

		System.Int32 childCount = bone.childCount

		if (childCount != 0)
		    ulong local9 = 0
		    ulong local10 = 0

		    System.Int32 childCount2 = bone.childCount

		    if (local9 < childCount2)

		        UnityEngine.Transform child = bone.GetChild(local9) //(Int32 index)

		        UnityEngine.Vector3 position2 = bone.position
		        System.Single single2 = position2.z

		        UnityEngine.Vector3 position3 = bone.position
		        System.Single single3 = position3.z
		        System.Single single4 = pos.z

		        [instruction error - managed method being called is null]
		          = single4.

		        [instruction error - managed method being called is null]
		          = single4.

		        [instruction error - managed method being called is null]
		          = single4.

		        [instruction error - managed method being called is null]

		        if (single4 == 0)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (single4 != 0)
                    goto INSN_1836C0BBC
                endif

		        if (local10 <= 0x3F800000)
                    goto INSN_1836C0BC0
                endif

		        INSN_1836C0BBC:

		        INSN_1836C0BC0:

		        [instruction error - managed method being called is null]
		          = single4.
		        System.Single single5 = pos.z

		        System.Single single6 = UnityEngine.Vector3.Distance()

		        System.Single single7 = UnityEngine.Mathf.Max(single6, local10) //(Single a, Single b)

		        [instruction error - managed method being called is null]
		          = single5.
		        d.z = 0
		        local9 += 1
		    endif
            
		    return constant1
		endif
        

		UnityEngine.Vector3 position4 = bone.position
		System.Single single8 = position4.z
		System.Single single9 = pos.z

		System.Single single10 = UnityEngine.Vector3.Distance()
		ulong local41 = 0

		System.Single single11 = UnityEngine.Mathf.Max(single10, local41) //(Single a, Single b)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Collections.Generic.List`1<UnityEngine.Transform> GetUseBoneTransformList(UnityEngine.Transform[] bones, UnityEngine.Mesh mesh)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list..ctor()

		System.Boolean boolean = UnityEngine.Object.op_Implicit(mesh) //(Object exists)

		if (boolean != False)
		    System.Collections.Generic.List`1<System.Int32> list2 = new System.Collections.Generic.List`1<System.Int32>()

		    list2..ctor()
		    System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		    hashSet..ctor()

		    UnityEngine.BoneWeight[] boneWeightsImpl = mesh.GetBoneWeightsImpl()
		    ulong local12 = 0
		    System.Int32 length = boneWeightsImpl.Length

		    if (local4 < length)
		        local4 += 1
		        UnityEngine.BoneWeight local14 = boneWeightsImpl[local4]
		        UnityEngine.BoneWeight local15 = boneWeightsImpl[local4]

		        [instruction error - managed method being called is null]

		        if (local14 > local12)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean2 = hashSet.Add(local4) //(T item)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (local14 <= local12)
                    goto INSN_1836C1791
                endif

		        [instruction error - managed method being called is null]

		        System.Boolean boolean3 = hashSet.Add(local4) //(T item)

		        INSN_1836C1791:

		        [instruction error - managed method being called is null]

		        if (local14 <= local12)
                    goto INSN_1836C17C8
                endif

		        [instruction error - managed method being called is null]

		        System.Boolean boolean4 = hashSet.Add(boolean3) //(T item)

		        INSN_1836C17C8:

		        [instruction error - managed method being called is null]

		        if (local14 <= local12)
                    goto INSN_1836C17FF
                endif

		        System.Int32 boneIndex3 = .boneIndex3

		        System.Boolean boolean5 = hashSet.Add(boneIndex3) //(T item)

		        INSN_1836C17FF:
		        local4 += 1
		    endif
            

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean6 = .MoveNext()

		    if (boolean6 == False)
                goto INSN_1836C188B
            endif
		    UnityEngine.Transform transform = bones[local3]

		    list.Add(transform) //(T item)

		    INSN_1836C188B:

		    .Dispose()

		    if (local33 != 0)
                goto INSN_1836C1927
            endif
		endif
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static System.Void CalcTetraMesh(System.Collections.Generic.List`1<UnityEngine.Vector3> posList, System.Int32& tetraCount, System.Collections.Generic.List`1<System.Int32>& tetraIndexList, System.Collections.Generic.List`1<System.Single>& tetraSizeList)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		tetraIndexList._items = list
		System.Collections.Generic.List`1<System.Single> list2 = new System.Collections.Generic.List`1<System.Single>()

		list2..ctor()
		tetraSizeList._items = list2
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex> list3 = new System.Collections.Generic.List`1<MagicaCloth.MeshUtility/TetraVertex>()

		list3..ctor()
		System.Int32 _size = posList._size

		if (local5 < _size)
		    ulong local10 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    MagicaCloth.MeshUtility/TetraVertex tetraVertex = new MagicaCloth.MeshUtility/TetraVertex()

		    tetraVertex..ctor()

		    list3.Add(tetraVertex) //(T item)
		    local5 += 1
		    local5 += 12
		endif
        

		if (_size != 0)
            goto INSN_1836BF921
        endif
		ulong local14 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1836BF921:
		T[] _items = posList._items
		T local16 = _items[1]

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single = one.z

		..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1836BFA28
        endif

		.Encapsulate()

		INSN_1836BFA28:
		local5 += 1
		ulong local27 = 0

		.Dispose()

		if (local5 != 0)
            goto INSN_1836C0852
        endif

		if (local5 == 0)
            goto INSN_1836BFABE
        endif
		System.Int32 -1 = 4294967295

		INSN_1836BFABE:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Single single2 = UnityEngine.Mathf.Max()

		[instruction error - managed method being called is null]

		System.Single single3 = UnityEngine.Mathf.Max(single2, local37) //(Single a, Single b)
		single2 = single3
		System.Single local40 = single2 * 100
		MagicaCloth.MeshUtility/TetraVertex tetraVertex2 = new MagicaCloth.MeshUtility/TetraVertex()

		tetraVertex2..ctor()
		MagicaCloth.MeshUtility/TetraVertex tetraVertex3 = new MagicaCloth.MeshUtility/TetraVertex()

		tetraVertex3..ctor()
		MagicaCloth.MeshUtility/TetraVertex tetraVertex4 = new MagicaCloth.MeshUtility/TetraVertex()

		tetraVertex4..ctor()
		MagicaCloth.MeshUtility/TetraVertex tetraVertex5 = new MagicaCloth.MeshUtility/TetraVertex()

		tetraVertex5..ctor()

		[instruction error - managed method being called is null]
		  = tetraVertex5.
		tetraVertex2.pos.z = tetraVertex5

		[instruction error - managed method being called is null]
		  = tetraVertex5.
		tetraVertex3.pos.z = local40

		[instruction error - managed method being called is null]
		  = local40.
		tetraVertex4.pos.z = local40

		[instruction error - managed method being called is null]
		  = local40.
		tetraVertex5.pos.z = local40
		System.Int32 _size2 = list3._size
		tetraVertex2.index = _size2
		_size2 += 1
		tetraVertex3.index = _size2
		_size2 += 1
		System.Int32 local55 = _size2 + 1
		tetraVertex4.index = _size2
		tetraVertex5.index = local55

		list3.Add(tetraVertex2) //(T item)

		list3.Add(tetraVertex3) //(T item)

		list3.Add(tetraVertex4) //(T item)

		list3.Add(tetraVertex5) //(T item)
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/Tetra> list4 = new System.Collections.Generic.List`1<MagicaCloth.MeshUtility/Tetra>()

		list4..ctor()
		MagicaCloth.MeshUtility/Tetra tetra = new MagicaCloth.MeshUtility/Tetra()

		tetra..ctor(tetraVertex2, tetraVertex3, tetraVertex4, tetraVertex5) //(TetraVertex a, TetraVertex b, TetraVertex c, TetraVertex d)

		tetra.CalcCircumcircle()

		list4.Add(tetra) //(T item)
		System.Collections.Generic.Dictionary`2<System.UInt64,MagicaCloth.MeshUtility/Tetra> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt64,MagicaCloth.MeshUtility/Tetra>()

		dictionary..ctor()

		System.UInt64 tetraHash = tetra.GetTetraHash()
		throw new System.NullReferenceException()
		System.Int32 _size3 = list3._size

		if (local27 >= local62)
            goto INSN_1836C0571
        endif
		ulong local64 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = list3._items
		T t = _items2[local27]
		System.Collections.Generic.List`1<MagicaCloth.MeshUtility/Tetra> list5 = new System.Collections.Generic.List`1<MagicaCloth.MeshUtility/Tetra>()

		list5..ctor()

		if (local27 >= )
            goto INSN_1836C034F
        endif

		System.Boolean boolean2 = list5.ContainsPoint()

		if (boolean2 == False)
		      = .

		    [instruction error - managed method being called is null]

		    if (boolean2 != False)
		        T[] _items3 = list5._items

		        if (_items3.Length <= 0)
		            ulong local72 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        endif
                
		          = boolean2.

		        if (_items3.Length > 1)
                    goto INSN_1836C0038
                endif
		        ulong local74 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items4 = list5._items

		        INSN_1836C0038:
		          = boolean2.

		        if (_items4.Length > 2)
                    goto INSN_1836C005C
                endif
		        ulong local76 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_1836C005C:
		          = boolean2.
		        MagicaCloth.MeshUtility/Tetra tetra2 = new MagicaCloth.MeshUtility/Tetra()

		        tetra2..ctor()
		        T[] _items5 = list5._items

		        if (_items5.Length > 0)
                    goto INSN_1836C00BD
                endif
		        ulong local80 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items6 = list5._items

		        INSN_1836C00BD:
		        System.Single single4 = tetra2.circumCenter.z

		        if (_items6.Length > 2)
                    goto INSN_1836C00E7
                endif
		        ulong local83 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items7 = list5._items

		        INSN_1836C00E7:
		          = single4.

		        if (_items7.Length > 3)
                    goto INSN_1836C010B
                endif
		        ulong local85 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_1836C010B:
		          = single4.
		        MagicaCloth.MeshUtility/Tetra tetra3 = new MagicaCloth.MeshUtility/Tetra()

		        tetra3..ctor()
		        T[] _items8 = list5._items

		        if (_items8.Length > 0)
                    goto INSN_1836C016C
                endif
		        ulong local89 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items9 = list5._items

		        INSN_1836C016C:
		        System.Single single5 = tetra3.circumCenter.z

		        if (_items9.Length > 3)
                    goto INSN_1836C0196
                endif
		        ulong local92 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items10 = list5._items

		        INSN_1836C0196:
		          = single5.

		        if (_items10.Length > 1)
                    goto INSN_1836C01BA
                endif
		        ulong local94 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_1836C01BA:
		          = single5.
		        MagicaCloth.MeshUtility/Tetra tetra4 = new MagicaCloth.MeshUtility/Tetra()

		        tetra4..ctor()
		        T[] _items11 = list5._items

		        if (_items11.Length > 1)
                    goto INSN_1836C021B
                endif
		        ulong local98 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items12 = list5._items

		        INSN_1836C021B:
		        UnityEngine.Vector3 tetraCenter = tetra4.tetraCenter

		        if (_items12.Length > 2)
                    goto INSN_1836C0245
                endif
		        ulong local101 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items13 = list5._items

		        INSN_1836C0245:
		          = tetraCenter.

		        if (_items13.Length > 3)
                    goto INSN_1836C0269
                endif
		        ulong local103 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_1836C0269:
		          = tetraCenter.
		        MagicaCloth.MeshUtility/Tetra tetra5 = new MagicaCloth.MeshUtility/Tetra()

		        tetra5..ctor()

		        list5.Add(tetra2) //(T item)

		        list5.Add(tetra3) //(T item)

		        list5.Add(tetra4) //(T item)

		        list5.Add(tetra5) //(T item)

		        System.UInt64 tetraHash2 = list5.GetTetraHash()

		        System.Boolean boolean3 = dictionary.Remove(tetraHash2) //(TKey key)

		        list4.RemoveAt(local27) //(Int32 index)
		    endwhile
            
		    goto INSN_1836C08E4
            
		    local27 += 1

		    INSN_1836C034F:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_1836C046F
            endif

		    System.UInt64 tetraHash3 = local4.GetTetraHash()
		    throw new System.NullReferenceException()

		    if (local114 == 0)
                goto INSN_1836C0430
            endif

		    MagicaCloth.MeshUtility/Tetra item = dictionary.Item

		    System.Boolean boolean5 = dictionary.Remove(tetraHash3) //(TKey key)

		    System.Boolean boolean6 = list4.Remove(item) //(T item)

		    INSN_1836C0430:

		    item.CalcCircumcircle()
		    throw new System.NullReferenceException()

		    list4.Add(item) //(T item)

		    INSN_1836C046F:
		    local29 += 1
		    ulong local122 = 0

		    .Dispose()

		    if (local29 != 0)
                goto INSN_1836C08D3
            endif

		    if (local29 == 0)
                goto INSN_1836C0563
            endif
		    System.Int32 local123 = local29 - 1

		    INSN_1836C0563:
		    local27 += 1

		    INSN_1836C0571:
		    System.Int64 local124 = 32
		    System.Int32 _size4 = list4._size

		    if (local122 >= _size4)
                goto INSN_1836C0634
            endif
		    ulong local126 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Boolean boolean7 = local29.ContainsPoint(tetraVertex2, tetraVertex3, tetraVertex4, tetraVertex5) //(TetraVertex p1, TetraVertex p2, TetraVertex p3, TetraVertex p4)

		    if (boolean7 != False)
                goto INSN_1836C05F7
            endif
		    local122 += 1
		    local124 += 8

		    INSN_1836C05F7:

		    System.UInt64 tetraHash4 = local29.GetTetraHash()

		    System.Boolean boolean8 = dictionary.Remove(tetraHash4) //(TKey key)

		    list4.RemoveAt(local122) //(Int32 index)

		    INSN_1836C0634:

		    System.Boolean boolean9 = list3.Remove(tetraVertex2) //(T item)

		    System.Boolean boolean10 = list3.Remove(tetraVertex3) //(T item)

		    System.Boolean boolean11 = list3.Remove(tetraVertex4) //(T item)

		    System.Boolean boolean12 = list3.Remove(tetraVertex5) //(T item)
		    System.Int32 _size5 = list4._size

		    if (local122 >= _size5)
                goto INSN_1836C06ED
            endif
		    ulong local137 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items14 = list4._items
		     local139 = _items14[local124]

		    System.Boolean boolean13 = local139.Verification()

		    if (boolean13 == False)
                goto INSN_1836C06D8
            endif
		    local122 += 1
		    local124 += 8

		    INSN_1836C06D8:

		    list4.RemoveAt(local122) //(Int32 index)

		    INSN_1836C06ED:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean14 = .MoveNext()

		    if (boolean14 == False)
                goto INSN_1836C07E7
            endif

		    while (local122 < 4)
		          = local4.
		          = boolean14.

		        local122.Add(local122) //(T item)
		        local122 += 1
		    endwhile
            
		      = local4.

		    local122.Add(local122) //(T item)

		    INSN_1836C07E7:

		    .Dispose()

		    if (local123 != 0)
                goto INSN_1836C091B
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_1836C0852:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MeshUtility
	static UnityEngine.Transform GetReplaceBone(UnityEngine.Transform now, System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		if (constant1 == 0)
		endif
        
		throw new System.NullReferenceException()

		if (local2 == 0)
            goto INSN_1836C0DBF
        endif

		UnityEngine.Transform item = boneReplaceDict.Item
		return item

		INSN_1836C0DBF:
		return constant9
		throw new System.NullReferenceException()


