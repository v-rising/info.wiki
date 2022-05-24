Type: MapZoneAreaMarker


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Void Awake()

		this.CheckInit()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Void CheckInit()

		if (this._V3 == 0)
		    UnityEngine.Vector3[] local1 = new UnityEngine.Vector3[32]
		    this._V3 = local1
		endif
        

		if (this._UV2 != 0)
            goto INSN_18107CAF2
        endif
		UnityEngine.Vector2[] local2 = new UnityEngine.Vector2[32]
		this._UV2 = local2

		INSN_18107CAF2:

		if (this._WorldCorners != 0)
            goto INSN_18107CB23
        endif
		UnityEngine.Vector3[] local3 = new UnityEngine.Vector3[4]
		this._WorldCorners = local3

		INSN_18107CB23:
		UnityEngine.Mesh _Mesh = this._Mesh
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Mesh, local6) //(Object x, Object y)

		if (boolean == False)
            goto INSN_18107CB7F
        endif
		UnityEngine.Mesh mesh = new UnityEngine.Mesh()

		mesh..ctor()
		this._Mesh = mesh

		INSN_18107CB7F:

		this.ClearIndices()
		this._Hover = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Void Update()

		if (this._Hover != False)
		else
		    UnityEngine.Color _HoverColor = this._HoverColor
		    UnityEngine.Color _NormalColor = this._NormalColor
		endif
        
		ulong local5 = 0

		System.Single time = UnityEngine.Time.time
		CanvasMesh canvasMesh = this.CanvasMesh
		System.Single local9 = time * 4

		UnityEngine.Color color = UnityEngine.Color.Lerp()

		canvasMesh.set_color()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Boolean SetData(UnityEngine.Vector3[] vertices, System.Int32[] indices, System.Int32 frameIndex, UnityEngine.Color baseColor, UnityEngine.Matrix4x4 worldToAnchoredSpace, UnityEngine.Matrix4x4 projSpace, UnityEngine.Vector2 mousePosition, UnityEngine.Bounds& worldBounds)
		ulong local9 = 0

		this.CheckInit()
		this._NormalColor = constant6
		this._NormalColor.a = 0.35
		this._HoverColor = constant6
		this._HoverColor.a = 0.65
		System.Int32 length = vertices.Length

		System.Array.Resize<UnityEngine.Vector3>()
		System.Int32 length2 = vertices.Length

		System.Array.Resize<UnityEngine.Vector2>()
		UnityEngine.Vector3[] vector3Array = this._V3
		ulong local14 = 0
		ulong local15 = 0

		while (local14 < vector3Array.Length)
		    System.Int32 0 = 0
		    UnityEngine.Vector3 vector3 = vertices[]

		    UnityEngine.Vector3 vector32 = local14.MultiplyPoint()
		    UnityEngine.Vector3[] vector3Array2 = this._V3
		    local15 += 1
		    System.Single single = vector32.z
		    vector3Array2[1] = single
		    local14 = local15
		    UnityEngine.Vector3[] vector3Array3 = this._V3
		endwhile
        
		UnityEngine.Vector2[] _UV2 = this._UV2
		ulong local25 = 0
		ulong local26 = 0

		if (local26 < _UV2.Length)
		    System.Int32 0 = 0

		    UnityEngine.Vector3 vector33 = local26.MultiplyPoint()
		    local25 += 1
		    local26 = local25
		    _UV2[0] = constant22
		    _UV2[0] = constant23
		    UnityEngine.Vector2[] _UV22 = this._UV2

		    if (_UV22 == 0)
		    endwhile
            
		    goto INSN_18107D432
            
		else

		    System.Boolean isInAnyTriangle = this.IsInAnyTriangle()
		    this._Hover = isInAnyTriangle

		    if (isInAnyTriangle != this._PrevHover)
		        ulong local34 = 0

		        System.Single time = UnityEngine.Time.time
		        this._Time = time
		    endif
            
		    UnityEngine.Mesh _Mesh = this._Mesh
		    this._PrevHover = isInAnyTriangle

		    _Mesh.Clear()
		    UnityEngine.Mesh _Mesh2 = this._Mesh
		    UnityEngine.Vector3[] vector3Array4 = this._V3

		    _Mesh2.SetVertices(vector3Array4) //(Vector3[] inVertices)
		    UnityEngine.Mesh _Mesh3 = this._Mesh
		    UnityEngine.Vector2[] _UV23 = this._UV2
		    ulong local45 = 0

		    _Mesh3.SetUVs(local45, _UV23) //(Int32 channel, Vector2[] uvs)
		    UnityEngine.Mesh _Mesh4 = this._Mesh

		    _Mesh4.SetTriangles()
		    UnityEngine.Mesh _Mesh5 = this._Mesh

		    _Mesh5.RecalculateNormals()
		    UnityEngine.Mesh _Mesh6 = this._Mesh

		    _Mesh6.RecalculateBounds()
		    UnityEngine.Mesh _Mesh7 = this._Mesh

		    UnityEngine.Bounds bounds = _Mesh6.bounds

		    [instruction error - managed method being called is null]
		    CanvasMesh canvasMesh = this.CanvasMesh
		    UnityEngine.Mesh _Mesh8 = this._Mesh
		    canvasMesh.Mesh = _Mesh8

		    if (local25 <= this._PrevFrame)
                goto INSN_18107D59E
            endif
		    CanvasMesh canvasMesh2 = this.CanvasMesh

		    canvasMesh2.SetVerticesDirty()

		    INSN_18107D59E:
		    UnityEngine.Mesh _Mesh9 = this._Mesh
		    this._PrevFrame = local25
		    UnityEngine.RectTransform canvasMeshRect = this.CanvasMeshRect

		    UnityEngine.Bounds bounds2 = canvasMesh2.bounds

		    UnityEngine.Vector3 size = canvasMesh2.size
		    UnityEngine.Mesh _Mesh10 = this._Mesh

		    UnityEngine.Bounds bounds3 = canvasMesh2.bounds

		    UnityEngine.Vector3 size2 = canvasMesh2.size

		    canvasMeshRect.set_sizeDelta()
		    UnityEngine.RectTransform canvasMeshRect2 = this.CanvasMeshRect

		    canvasMeshRect2.set_anchoredPosition()
		    UnityEngine.RectTransform canvasMeshRect3 = this.CanvasMeshRect
		    UnityEngine.Vector3[] _WorldCorners = this._WorldCorners

		    canvasMeshRect3.GetWorldCorners(_WorldCorners) //(Vector3[] fourCornersArray)

		    UnityEngine.Bounds bounds4 = canvasMeshRect3.BoundsFromCorners()
		    bounds4.m_Center = constant54
		    System.Boolean _Hover = this._Hover
		    return _Hover
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Boolean SetData(Unity.Collections.NativeArray`1<Unity.Mathematics.float2> vertices, UnityEngine.Color baseColor, UnityEngine.Matrix4x4 worldToAnchoredSpace, UnityEngine.Matrix4x4 projSpace, UnityEngine.Vector2 mousePosition, System.Boolean mouseInRevealedArea, UnityEngine.Bounds& worldBounds)
		ulong local8 = 0

		this.CheckInit()
		this._NormalColor = constant6
		this._NormalColor.a = 0.35
		this._HoverColor = constant6
		this._HoverColor.a = 0.65

		System.Array.Resize<UnityEngine.Vector3>()

		System.Array.Resize<UnityEngine.Vector2>()
		UnityEngine.Vector3[] vector3Array = this._V3
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0

		while (local13 < vector3Array.Length)

		    UnityEngine.Vector3 vector3 = local13.MultiplyPoint()
		    UnityEngine.Vector3[] vector3Array2 = this._V3
		    local15 += 8
		    local13 = local14
		    local14 += 1
		    System.Int32 0 = 0
		    local13 = local14
		    System.Single single = vector3.z
		    vector3Array2[1] = single
		    UnityEngine.Vector3[] vector3Array3 = this._V3
		endwhile
        
		UnityEngine.Vector2[] _UV2 = this._UV2
		ulong local27 = 0
		ulong local28 = 0
		ulong local29 = 0

		if (local28 < _UV2.Length)

		    UnityEngine.Vector3 vector32 = local28.MultiplyPoint()
		    local29 += 8
		    local27 += 1
		    local28 = local27
		    _UV2[0] = constant23
		    _UV2[0] = constant24
		    UnityEngine.Vector2[] _UV22 = this._UV2

		    if (_UV22 == 0)
		    endwhile
            
		    goto INSN_18107D9A8
            
		else
		    ulong local34 = 0
		    UnityEngine.Vector3[] vector3Array4 = this._V3

		    System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon(local28, vector3Array4) //(float2 point, Vector3[] polygon)
		    this._Hover = isInPolygon

		    if (isInPolygon != this._PrevHover)
		        ulong local38 = 0

		        System.Single time = UnityEngine.Time.time
		        this._Time = time
		    endif
            
		    this._PrevHover = isInPolygon

		    this.Triangulate()
		    UnityEngine.Mesh _Mesh = this._Mesh

		    _Mesh.Clear()
		    UnityEngine.Mesh _Mesh2 = this._Mesh
		    UnityEngine.Vector3[] vector3Array5 = this._V3

		    _Mesh2.SetVertices(vector3Array5) //(Vector3[] inVertices)
		    UnityEngine.Mesh _Mesh3 = this._Mesh
		    UnityEngine.Vector2[] _UV23 = this._UV2
		    ulong local50 = 0

		    _Mesh3.SetUVs(local50, _UV23) //(Int32 channel, Vector2[] uvs)
		    UnityEngine.Mesh _Mesh4 = this._Mesh
		    System.Collections.Generic.List`1<System.Int32> _Indices = this._Indices
		    ulong local53 = 0
		    ulong local54 = 0

		    _Mesh4.SetTriangles(_Indices, local54, local53) //(List`1 triangles, Int32 submesh, Boolean calculateBounds)
		    UnityEngine.Mesh _Mesh5 = this._Mesh

		    _Mesh5.RecalculateNormals()
		    UnityEngine.Mesh _Mesh6 = this._Mesh

		    _Mesh6.RecalculateBounds()
		    UnityEngine.Mesh _Mesh7 = this._Mesh

		    UnityEngine.Bounds bounds = _Mesh6.bounds

		    [instruction error - managed method being called is null]
		    CanvasMesh canvasMesh = this.CanvasMesh
		    UnityEngine.Mesh _Mesh8 = this._Mesh
		    canvasMesh.Mesh = _Mesh8
		    UnityEngine.Mesh _Mesh9 = this._Mesh
		    UnityEngine.RectTransform canvasMeshRect = this.CanvasMeshRect

		    UnityEngine.Bounds bounds2 = .bounds

		    UnityEngine.Vector3 size = .size
		    UnityEngine.Mesh _Mesh10 = this._Mesh

		    UnityEngine.Bounds bounds3 = .bounds

		    UnityEngine.Vector3 size2 = .size

		    canvasMeshRect.set_sizeDelta()
		    UnityEngine.RectTransform canvasMeshRect2 = this.CanvasMeshRect

		    canvasMeshRect2.set_anchoredPosition()
		    UnityEngine.RectTransform canvasMeshRect3 = this.CanvasMeshRect
		    UnityEngine.Vector3[] _WorldCorners = this._WorldCorners

		    canvasMeshRect3.GetWorldCorners(_WorldCorners) //(Vector3[] fourCornersArray)

		    UnityEngine.Bounds bounds4 = canvasMeshRect3.BoundsFromCorners()
		    bounds4.m_Center = constant54
		    System.Boolean _Hover = this._Hover
		    return _Hover
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Boolean IsInAnyTriangle(UnityEngine.Vector3[] vertices, System.Int32[] indices, UnityEngine.Vector2 position)
		System.Int32 length = indices.Length
		  = local5 * length
		 += constant2
		length -= this

		if (indices == 0)
		    System.Int32 local6 = length - 1
		    ulong local7 = 0
		    ulong local8 = 0

		    if (local7 < length)
		        System.Int32 int32 = indices[local7]
		        System.Int32 1 = 1
		        System.Int32 int322 = indices[]
		        local7 += 2
		        System.Int32 int323 = indices[local7]
		        System.Int32 length2 = vertices.Length
		        UnityEngine.Vector3 vector3 = vertices[local7]
		        UnityEngine.Vector3 vector32 = vertices[local7]
		        UnityEngine.Vector3 vector33 = vertices[local7]

		        if ( > local8)

		            if (vector3 > local8)

		                if (local6 != 0)
                            goto INSN_18107D123
                        endif
		            endif
                    
		            local7 += 3

		            INSN_18107D123:
		            System.Int64 local18 = 1
		            return local18
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	UnityEngine.Bounds BoundsFromCorners(UnityEngine.Vector3[] corners)
		ulong local3 = 0
		this. = local3
		this. = local3
		this.m_CachedPtr = local3
		System.Single local7 =  * 0.5
		System.Single local8 =  * 0.5

		this..ctor()
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Void ClearIndices()
		System.Collections.Generic.List`1<System.Int32> _Indices = this._Indices

		if (_Indices != 0)

		    _Indices.Clear()
		    return
		endif
        
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor(32) //(Int32 capacity)
		this._Indices = list



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Void Triangulate(UnityEngine.Vector3[]& m_points)
		ulong local2 = 0

		this.ClearIndices()
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32[] local3 = new System.Int32[local2]
		  = local2.
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		if (il2cppMethodInfo > 0)
		    System.Int32 0 = 0
		      =  * .
		    local4 += 1
		      =  * .
		endwhile
        
		goto INSN_18107E2FC
        
		System.Single local7 = local6 * 0.5
		ulong local8 = 0

		if (local7 > local5)
            goto INSN_18107E290
        endif

		if ( <= 0)
            goto INSN_18107E144
        endif
		local8 += 1
		local3[0] = local2
		endwhile
    
		goto INSN_18107E2FC
    

		if ( <= 2)
        goto INSN_18107E2B8
    endif

		if (local8 <= 0)
        goto INSN_18107E2CD
    endif
		ulong local9 = 0
		System.Int32 1 = 1
		ulong local12 = 0

		System.Boolean boolean = this.Snip()

		if (boolean == False)
        goto INSN_18107E27E
    endif
		System.Int32 length = local3.Length
		System.Int32 int32 = local3[]
		System.Collections.Generic.List`1<System.Int32> _Indices = this._Indices
		System.Int32 int322 = local3[local12]
		System.Int32 int323 = local3[local9]

		_Indices.Add(int323) //(T item)
		System.Collections.Generic.List`1<System.Int32> _Indices2 = this._Indices
		int323 = int32

		_Indices2.Add(int323) //(T item)
		System.Collections.Generic.List`1<System.Int32> _Indices3 = this._Indices
		int323 = int322

		_Indices3.Add(int323) //(T item)

		if ( >= )
        goto INSN_18107E279
    endif
		System.Int32 length2 = local3.Length
		 += 1
		 += 1
		System.Int32 int324 = local3[length2]
		local3[0] = int324

		INSN_18107E279:

		INSN_18107E27E:

		if ( <= 2)
        goto INSN_18107E2B8
    endif

		INSN_18107E290:

		if ( > 0)
		local3[0] = 1
		 += 1
		endwhile
    
		goto INSN_18107E2FC
    

		INSN_18107E2B8:
		System.Collections.Generic.List`1<System.Int32> _Indices4 = this._Indices

		_Indices4.Reverse()

		INSN_18107E2CD:
		return

		INSN_18107E2FC:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Single Area(UnityEngine.Vector3[]& m_points)
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local2 = 0
		ulong local3 = 0

		if (m_points > 0)
		    System.Int32 0 = 0
		      =  * .
		    local2 += 1
		      =  * .
		endwhile
        
		goto INSN_18107C91A
        
		System.Single local4 = local3 * 0.5
		return local4

		INSN_18107C91A:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Boolean Snip(UnityEngine.Vector3[]& m_points, System.Int32 u, System.Int32 v, System.Int32 w, System.Int32 n, System.Int32[] V)
		//UNKNOWN CLASS OFFSET READ HERE
		  = .

		if (constant17 <= )
		    ulong local7 = 0

		    if (constant19 > 0)

		        while (local7 != u)

		            if (local7 != v)

		                if (local7 != constant10)

		                    System.Boolean boolean = .InsideTriangle()

		                    if (boolean != False)
                                goto INSN_18107DF3E
                            endif
		                endif
                        
		                local7 += 1

		                if (local7 >= constant19)
                            goto INSN_18107DEE0
                        endif
		            endwhile
                    
		            goto INSN_18107DECC
                    
		            return True
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Boolean InsideTriangle(UnityEngine.Vector2 A, UnityEngine.Vector2 B, UnityEngine.Vector2 C, UnityEngine.Vector2 P)
		ulong local5 = 0
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Boolean InsideTriangle2(UnityEngine.Vector2 p0, UnityEngine.Vector2 p1, UnityEngine.Vector2 p2, UnityEngine.Vector2 p)
		ulong local5 = 0
		System.Single local6 = p1 * 0.5
		  =  * .
		  = p0 * .
		  =  * .
		  = p1 * .

		if (constant5 > local5)

		    if (p0 > local5)
		    else
		        ulong local8 = 0
		    endif
            
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAreaMarker
	System.Void .ctor()
		this._PrevFrame = 4294967295

		base..ctor()
		return


