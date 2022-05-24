Type: TrailMesh


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static System.Void INTERNAL_CopyUV(ProjectM.Presentation.Trails.UVRect uvRect, System.Int32 particleCount, System.IntPtr uvBuffer)
		. = 11
		. = 6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static System.Void INTERNAL_CopyColor(System.IntPtr ringBuffer, System.Int32 startIndex, System.Int32 ringBufferSize, System.Int32 particleCount, System.IntPtr colorBuffer)
		. = 11
		. = 9
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static UnityEngine.Bounds INTERNAL_CopyVertex(System.IntPtr ringBuffer, System.Int32 startIndex, System.Int32 ringBufferSize, System.Int32 particleCount, System.Int32 maxParticleCount, System.IntPtr vertexBuffer)
		. = 11
		. = 10
		. = 32
		. = 0
		ringBuffer.m_value = 
		return ringBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static UnityEngine.Bounds INTERNAL_CopyVertexFaceCamera(System.IntPtr ringBuffer, System.Int32 startIndex, System.Int32 ringBufferSize, System.Int32 particleCount, System.Int32 maxParticleCount, System.IntPtr vertexBuffer, System.IntPtr uvBuffer)
		. = 11
		. = 20
		. = 40
		. = 0
		ringBuffer.m_value = 
		return ringBuffer



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static System.Void INTERNAL_CopyUVFaceCamera(ProjectM.Presentation.Trails.UVRect uvRect, System.Int32 particleCount, System.IntPtr uvBuffer)
		. = 11
		. = 16
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static System.Void INTERNAL_CopyUVLifetimeFaceCamera(System.IntPtr particleBuffer, System.Int32 startIndex, System.Int32 ringBufferSize, System.Int32 particleCount, ProjectM.Presentation.Trails.UVRect uvRect, System.Single lifetime, System.Single time, System.IntPtr uvBuffer)
		. = 11
		. = 24
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static System.Void INTERNAL_CopyColorFaceCamera(System.IntPtr ringBuffer, System.Int32 startIndex, System.Int32 ringBufferSize, System.Int32 particleCount, System.IntPtr colorBuffer)
		. = 11
		. = 19
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static System.Void INTERNAL_CopyColorFaceCamera2(System.IntPtr particleBuffer, System.Int32 startIndex, System.Int32 ringBufferSize, System.Int32 particleCount, System.IntPtr colorBuffer)
		. = 11
		. = 20
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Int32 get_MaxParticleCount()
		System.Int32 _MaxParticleCount = this._MaxParticleCount
		return _MaxParticleCount



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	ProjectM.Presentation.Trails.MeshType get_MeshType()
		ProjectM.Presentation.Trails.MeshType _MeshType = this._MeshType
		return _MeshType



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Void Initialize(System.Int32 particleCount, ProjectM.Presentation.Trails.MeshType meshType)
		System.Int32 local3 = meshType.value__
		ulong local4 = 0

		if (local3 != 1)

		    if (local3 != 2)

		        UnityEngine.Debug.LogError("MeshType.Billboard is not supported anymore") //(Object message)
		    else
		    else
		    endif
            
		    UnityEngine.Vector3[] local6 = new UnityEngine.Vector3[local4]
		    this._Vertices = local6
		    UnityEngine.Vector3[] local7 = new UnityEngine.Vector3[local4]
		    this._Normals = local7
		    UnityEngine.Vector2[] local8 = new UnityEngine.Vector2[local4]
		    this._UV = local8
		    UnityEngine.Vector2[] local9 = new UnityEngine.Vector2[local4]
		    this._UV2 = local9
		    UnityEngine.Color32[] local10 = new UnityEngine.Color32[local4]
		    this._Color = local10
		    System.Int32[] local11 = new System.Int32[local4]
		    this._Quads = local11
		    UnityEngine.Mesh mesh = new UnityEngine.Mesh()

		    mesh..ctor()
		    this._Mesh = mesh
		    UnityEngine.Mesh _Mesh = this._Mesh

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("ParticleMesh(", string, ")") //(String str0, String str1, String str2)

		    _Mesh.name = string2
		    UnityEngine.Mesh _Mesh2 = this._Mesh

		    _Mesh2.MarkDynamic()

		    UnityEngine.MeshFilter component = base.GetComponent<UnityEngine.MeshFilter>()
		    UnityEngine.Mesh _Mesh3 = this._Mesh

		    component.sharedMesh = _Mesh3
		    this._MaxParticleCount = 0
		    this._MeshType = local3
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static ProjectM.Presentation.Trails.UVRect CalculateUVRect(System.Single age, System.Single cyclesPerSecond, System.Int32 tilesU, System.Int32 tilesV)
		ulong local4 = 0
		ulong local5 = 0

		if ( > local5)

		    System.Int32 int32 = UnityEngine.Mathf.FloorToInt(cyclesPerSecond) //(Single f)
		endif
        
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Void ResetIndices()
		this._MadeQuads = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Void UpdateMesh(System.Single time, System.Single timeStarted, ProjectM.Presentation.Trails.ParticleArrayData& particles, ProjectM.Presentation.Trails.EmitterData& emitterData)
		ulong local5 = 0
		ulong local6 = 0

		if ( > local6)

		    System.Int32 int32 = UnityEngine.Mathf.FloorToInt(time) //(Single f)
		endif
        

		UnityEngine.MeshRenderer component = base.GetComponent<UnityEngine.MeshRenderer>()

		[instruction error - managed method being called is null]

		if (component == 0)
            goto INSN_182C3C3CF
        endif

		if (component == 1)
            goto INSN_182C3C416
        endif

		if (component != 2)
            goto INSN_182C3C3CF
        endif

		this.UpdateTrailFaceCameraMesh()

		INSN_182C3C3CF:
		return

		this.UpdateTrailFaceCameraMeshNative()

		INSN_182C3C416:

		this.UpdateTrailMesh()

		this.UpdateTrailMeshNative()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Void UpdateTrailFaceCameraMesh(System.Single time, ProjectM.Presentation.Trails.ParticleArrayData& particles, ProjectM.Presentation.Trails.UVMode uvMode, ProjectM.Presentation.Trails.UVRect uvRect, System.Single lifetime)
		System.Int32 particlesAlive = particles.ParticlesAlive
		System.Int32 local7 = uvMode.value__
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local8 = 0
		System.Int32 minIndex = particles.MinIndex

		if (particlesAlive > 0)
		    minIndex += local8
		    System.Int64 local10 = minIndex * 52

		    if (local7 != 1)

		        if (local7 != 2)

		            if (local7 == 3)
		            endif
                    
		              = local8.

		            System.Single single = UnityEngine.Mathf.Lerp()
		            UnityEngine.Vector2[] vector2Array = this._UV
		            vector2Array[0] = single
		            vector2Array[0] = constant16
		            UnityEngine.Vector2[] vector2Array2 = this._UV
		            local8 += 1
		        else
		              = local8.

		            System.Single single2 = UnityEngine.Mathf.Lerp()
		            UnityEngine.Vector2[] vector2Array3 = this._UV
		            time = single2
		            vector2Array3[0] = time
		            vector2Array3[0] = constant21
		            UnityEngine.Vector2[] vector2Array4 = this._UV
		            local8 += 1
		        endif
                
		        vector2Array4[0] = constant23
		        vector2Array4[0] = time
		    endif
            
		    local8 += 2
		    local8 += 1
		endif
        

		if (particlesAlive <= 0)
            goto INSN_182C3D17F
        endif
		ProjectM.Presentation.Trails.ParticlePositionData[] positionData = particles.PositionData
		minIndex += local8
		UnityEngine.Vector3[] _Vertices = this._Vertices
		minIndex += 1
		ProjectM.Presentation.Trails.ParticlePositionData local26 = positionData[minIndex]
		System.Int32 0 = 0
		_Vertices[1] = minIndex
		UnityEngine.Vector3[] _Vertices2 = this._Vertices
		System.Int32 1 = 1
		_Vertices2[1] = constant30
		UnityEngine.Vector2[] _UV2 = this._UV2
		_UV2[0] = local26
		_UV2[0] = local8
		UnityEngine.Vector2[] _UV22 = this._UV2
		local8 += 2
		local8 += 1
		_UV22[0] = local26
		_UV22. = 1065353216

		INSN_182C3D17F:

		if (particlesAlive <= 0)
            goto INSN_182C3D210
        endif
		UnityEngine.Color32[] color = particles.Color
		System.Int32 0 = 0
		UnityEngine.Color32[] _Color = this._Color
		UnityEngine.Color32 color32 = color[]
		_Color[0] = color32
		UnityEngine.Color32[] _Color2 = this._Color
		local8 += 1
		local8 += 2
		_Color2[0] = color32
		local8 += 1

		INSN_182C3D210:
		particlesAlive += particlesAlive

		if (minIndex <= 0)
            goto INSN_182C3D27B
        endif
		UnityEngine.Vector3[] _Vertices3 = this._Vertices
		System.Int32 2 = 2
		UnityEngine.Vector3[] _Normals = this._Normals
		System.Int32 0 = 0
		local8 += 1
		UnityEngine.Vector3 local36 = _Vertices2[_Vertices3]
		_Normals[1] = local36

		INSN_182C3D27B:
		UnityEngine.Vector3[] _Vertices4 = this._Vertices
		UnityEngine.Vector3[] _Normals2 = this._Normals
		UnityEngine.Vector3 local39 = _Vertices4[1]
		_Normals2[1] = local39
		UnityEngine.Vector3[] _Vertices5 = this._Vertices
		UnityEngine.Vector3[] _Normals3 = this._Normals
		System.Int32 local42 = particlesAlive - 1
		UnityEngine.Vector3 local43 = _Vertices5[2]
		_Normals3[1] = local43
		UnityEngine.Vector3[] _Vertices6 = this._Vertices
		System.Int32 length = _Vertices6.Length
		particlesAlive += 18446744073709551612
		UnityEngine.Vector3[] _Normals4 = this._Normals
		_Normals4[1] = local43
		UnityEngine.Vector3[] _Normals5 = this._Normals
		_Normals5[1] = local43
		this._MadeQuads = False

		if (minIndex <= 0)
            goto INSN_182C3D56E
        endif
		System.Int64 local48 = 2
		System.Int32[] _Quads = this._Quads
		_Quads[0] = local43
		System.Int32[] _Quads2 = this._Quads
		System.Int32 1 = 1
		System.UInt32 local51 = local48 - 1
		_Quads2[0] = local51
		System.Int32[] _Quads3 = this._Quads
		local8 += 2
		System.UInt32 local53 = local48 + 1
		_Quads3[0] = local53
		System.Int32 3 = 3
		System.Int32[] _Quads4 = this._Quads
		_Quads4[0] = local48
		local48 += 2

		INSN_182C3D56E:
		UnityEngine.Vector3[] _Vertices7 = this._Vertices
		System.Int32 length2 = _Vertices7.Length
		System.Int32[] _Quads5 = this._Quads

		while (local8 < _Quads5.Length)
		    local8 += 1
		    _Quads5[0] = length2
		    System.Int32[] _Quads6 = this._Quads
		endwhile
        
		UnityEngine.Mesh _Mesh = this._Mesh
		UnityEngine.Vector3[] _Vertices8 = this._Vertices

		_Mesh.vertices = _Vertices8
		UnityEngine.Mesh _Mesh2 = this._Mesh
		UnityEngine.Color32[] _Color3 = this._Color

		_Mesh2.colors32 = _Color3
		UnityEngine.Mesh _Mesh3 = this._Mesh
		UnityEngine.Vector3[] _Normals6 = this._Normals

		_Mesh3.normals = _Normals6
		UnityEngine.Mesh _Mesh4 = this._Mesh
		UnityEngine.Vector2[] _UV23 = this._UV2

		_Mesh4.uv2 = _UV23
		UnityEngine.Mesh _Mesh5 = this._Mesh
		UnityEngine.Vector2[] vector2Array5 = this._UV

		_Mesh5.uv = vector2Array5
		UnityEngine.Mesh _Mesh6 = this._Mesh
		System.Int32[] _Quads7 = this._Quads
		ulong local76 = 0
		System.Int32 2 = 2

		_Mesh6.SetIndices(_Quads7, 2, local76, local77) //(Int32[] indices, MeshTopology topology, Int32 submesh, Boolean calculateBounds)
		UnityEngine.Mesh _Mesh7 = this._Mesh

		_Mesh7.RecalculateBounds()
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Void UpdateTrailFaceCameraMeshNative(System.Single time, ProjectM.Presentation.Trails.ParticleArrayData& particles, ProjectM.Presentation.Trails.UVMode uvMode, ProjectM.Presentation.Trails.UVRect uvRect, System.Single lifetime)
		System.Int32 local6 = uvMode.value__
		System.Int32 particlesAlive = particles.ParticlesAlive
		//UNKNOWN CLASS OFFSET READ HERE

		if (local6 != 1)
		    UnityEngine.Vector2[] vector2Array = this._UV

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Vector2>()
		else

		    System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<ProjectM.Presentation.Trails.Particle>()
		    UnityEngine.Vector2[] vector2Array2 = this._UV

		    System.IntPtr intPtr3 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Vector2>()
		    ulong local18 = 0
		endif
        
		ProjectM.Presentation.Trails.ParticlePositionData[] positionData = particles.PositionData

		System.IntPtr intPtr4 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<ProjectM.Presentation.Trails.ParticlePositionData>()
		UnityEngine.Vector3[] _Vertices = this._Vertices

		System.IntPtr intPtr5 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Vector3>()
		UnityEngine.Vector2[] _UV2 = this._UV2

		System.IntPtr intPtr6 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Vector2>()
		UnityEngine.Color32[] color = particles.Color

		System.IntPtr intPtr7 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Color32>()
		UnityEngine.Color32[] _Color = this._Color

		System.IntPtr intPtr8 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Color32>()
		particlesAlive += particlesAlive

		if ( <= 0)
            goto INSN_182C3C95E
        endif
		UnityEngine.Vector3[] _Vertices2 = this._Vertices
		System.Int32 2 = 2
		UnityEngine.Vector3[] _Normals = this._Normals
		System.Int32 0 = 0
		local18 += 1
		_Normals[1] = _Vertices2

		INSN_182C3C95E:
		UnityEngine.Vector3[] _Vertices3 = this._Vertices
		UnityEngine.Vector3[] _Normals2 = this._Normals
		UnityEngine.Vector3 local41 = _Vertices3[1]
		_Normals2[1] = local41
		UnityEngine.Vector3[] _Vertices4 = this._Vertices
		UnityEngine.Vector3[] _Normals3 = this._Normals
		System.Int32 local44 = particlesAlive - 1
		UnityEngine.Vector3 local45 = _Vertices4[2]
		_Normals3[1] = local45
		UnityEngine.Vector3[] _Vertices5 = this._Vertices
		System.Int32 length = _Vertices5.Length
		particlesAlive += 18446744073709551612
		UnityEngine.Vector3[] _Normals4 = this._Normals
		_Normals4[1] = local45
		UnityEngine.Vector3[] _Normals5 = this._Normals
		_Normals5[1] = local45
		UnityEngine.Mesh _Mesh = this._Mesh
		UnityEngine.Vector3[] _Vertices6 = this._Vertices

		_Mesh.vertices = _Vertices6
		UnityEngine.Mesh _Mesh2 = this._Mesh
		UnityEngine.Color32[] _Color2 = this._Color

		_Mesh2.colors32 = _Color2
		UnityEngine.Mesh _Mesh3 = this._Mesh
		UnityEngine.Vector3[] _Normals6 = this._Normals

		_Mesh3.normals = _Normals6
		UnityEngine.Mesh _Mesh4 = this._Mesh
		UnityEngine.Vector2[] _UV22 = this._UV2

		_Mesh4.uv2 = _UV22
		UnityEngine.Mesh _Mesh5 = this._Mesh
		UnityEngine.Vector2[] vector2Array3 = this._UV

		_Mesh5.uv = vector2Array3
		UnityEngine.Mesh _Mesh6 = this._Mesh

		_Mesh6.set_bounds()

		if (this._MadeQuads != False)
            goto INSN_182C3CD3B
        endif
		UnityEngine.Mesh _Mesh7 = this._Mesh

		System.Int32 vertexCount = _Mesh7.vertexCount

		if (particlesAlive <= 0)
            goto INSN_182C3CD14
        endif
		System.Int64 local70 = 2
		System.Int32[] _Quads = this._Quads
		_Quads[0] = vertexCount
		System.Int32[] _Quads2 = this._Quads
		System.Int32 1 = 1
		System.UInt32 local73 = local70 - 1
		_Quads2[0] = local73
		System.Int32[] _Quads3 = this._Quads
		local18 += 2
		System.UInt32 local75 = local70 + 1
		_Quads3[0] = local75
		System.Int32 3 = 3
		System.Int32[] _Quads4 = this._Quads
		_Quads4[0] = local70
		local70 += 2

		INSN_182C3CD14:
		UnityEngine.Mesh _Mesh8 = this._Mesh
		System.Int32[] _Quads5 = this._Quads
		ulong local79 = 0
		System.Int32 2 = 2

		_Mesh8.SetIndices(_Quads5, 2, local79, local80) //(Int32[] indices, MeshTopology topology, Int32 submesh, Boolean calculateBounds)
		this._MadeQuads = True

		INSN_182C3CD3B:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Void UpdateTrailMesh(System.Single time, ProjectM.Presentation.Trails.ParticleArrayData& particles, ProjectM.Presentation.Trails.UVMode uvMode, ProjectM.Presentation.Trails.UVRect uvRect, System.Single lifetime)
		System.Int32 particlesAlive = particles.ParticlesAlive
		ulong local7 = 0
		System.Int32 local8 = uvMode.value__
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local9 = 0
		System.Int32 minIndex = particles.MinIndex

		if (particlesAlive > 0)

		    if (local8 != 1)

		        if (local8 != 2)

		            if (local8 == 3)

		                System.Single single = UnityEngine.Mathf.Lerp()
		                UnityEngine.Vector2[] vector2Array = this._UV
		                vector2Array[0] = constant12
		                vector2Array[0] = single
		                UnityEngine.Vector2[] vector2Array2 = this._UV

		                System.Single single2 = UnityEngine.Mathf.Lerp()
		                System.Int32 1 = 1
		                vector2Array2[0] = single2
		                vector2Array2[0] = single
		                UnityEngine.Vector2[] vector2Array3 = this._UV
		                System.Int32 2 = 2
		            else

		                System.Single single3 = UnityEngine.Mathf.Lerp()
		                UnityEngine.Vector2[] vector2Array4 = this._UV
		                vector2Array4[0] = constant18
		                vector2Array4[0] = single3
		                UnityEngine.Vector2[] vector2Array5 = this._UV

		                System.Single single4 = UnityEngine.Mathf.Lerp()
		                System.Int32 1 = 1
		                vector2Array5[0] = single4
		                vector2Array5[0] = single3
		                UnityEngine.Vector2[] vector2Array6 = this._UV
		                System.Int32 2 = 2
		            else
		                local8 = minIndex
		                System.Int64 local26 = local8 * 52

		                System.Single single5 = UnityEngine.Mathf.Lerp(local26, time, time) //(Single a, Single b, Single t)
		                UnityEngine.Vector2[] vector2Array7 = this._UV
		                vector2Array7[0] = constant28
		                vector2Array7[0] = single5
		                UnityEngine.Vector2[] vector2Array8 = this._UV

		                System.Single single6 = UnityEngine.Mathf.Lerp()
		                System.Int32 1 = 1
		                vector2Array8[0] = single6
		                vector2Array8[0] = single5
		                UnityEngine.Vector2[] vector2Array9 = this._UV
		                System.Int32 2 = 2
		            endif
                    
		            vector2Array9[0] = single5
		            vector2Array9[0] = constant33
		        endif
                
		        local7 += 3
		        local9 += 1
		    endwhile
            
		    goto INSN_182C3E3FD
            
		    ulong local33 = 0
		    ulong local34 = 0

		    if (particlesAlive <= 0)
                goto INSN_182C3E6C6
            endif
		    ProjectM.Presentation.Trails.ParticlePositionData[] positionData = particles.PositionData
		    System.Int32 0 = 0
		    minIndex += 1
		    ProjectM.Presentation.Trails.ParticlePositionData local38 = positionData[minIndex]
		    ProjectM.Presentation.Trails.ParticlePositionData local39 = positionData[minIndex]

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Vector3[] _Vertices = this._Vertices
		    System.Single single7 = vector3.z
		    System.Int32 0 = 0
		    _Vertices[1] = local38
		    UnityEngine.Vector3[] _Vertices2 = this._Vertices
		    System.Int32 1 = 1
		    _Vertices2[1] = 1
		    UnityEngine.Vector3[] _Vertices3 = this._Vertices
		    local33 += 2
		    System.Int32 0 = 0
		    local33 += 3
		    local34 += 1
		    _Vertices3[1] = local38

		    INSN_182C3E6C6:
		    ulong local45 = 0
		    ulong local46 = 0

		    if (particlesAlive <= 0)
                goto INSN_182C3E775
            endif
		    UnityEngine.Color32[] color = particles.Color
		    System.Int32 0 = 0
		    UnityEngine.Color32[] _Color = this._Color
		    UnityEngine.Color32 color32 = color[minIndex]
		    _Color[0] = color32
		    UnityEngine.Color32[] _Color2 = this._Color
		    System.Int32 1 = 1
		    _Color2[0] = color32
		    UnityEngine.Color32[] _Color3 = this._Color
		    local45 += 2
		    local45 += 3
		    _Color3[0] = color32
		    local46 += 1

		    INSN_182C3E775:
		    ulong local52 = 0
		    this._MadeQuads = False
		    System.Int32 -3 = 4294967293

		    if (-3 <= 0)
                goto INSN_182C3E8B6
            endif
		    System.Int32 4 = 4
		    System.Int32[] _Quads = this._Quads
		    _Quads[0] = color32
		    System.Int32[] _Quads2 = this._Quads
		    System.Int32 1 = 1
		    _Quads2[0] = local34
		    System.Int32[] _Quads3 = this._Quads
		    System.Int32 2 = 2
		    _Quads3[0] = 4
		    System.Int32[] _Quads4 = this._Quads
		    System.Int32 3 = 3
		    _Quads4[0] = _Quads3
		    System.Int32[] _Quads5 = this._Quads
		    local52 += 4
		    _Quads5[0] = local34
		    System.Int32[] _Quads6 = this._Quads
		    local52 += 5
		    _Quads6[0] = _Quads5
		    System.Int32[] _Quads7 = this._Quads
		    local52 += 6
		    _Quads7[0] = _Quads5
		    System.Int32 7 = 7
		    System.Int32[] _Quads8 = this._Quads
		    _Quads8[0] = 4
		     += 3

		    INSN_182C3E8B6:
		    UnityEngine.Vector3[] _Vertices4 = this._Vertices
		    System.Int32 length = _Vertices4.Length
		    System.Int32[] _Quads9 = this._Quads

		    while (local52 < _Quads9.Length)
		        local52 += 1
		        _Quads9[0] = length
		        System.Int32[] _Quads10 = this._Quads
		    endwhile
            
		    UnityEngine.Mesh _Mesh = this._Mesh
		    UnityEngine.Vector3[] _Vertices5 = this._Vertices

		    _Mesh.vertices = _Vertices5
		    UnityEngine.Mesh _Mesh2 = this._Mesh
		    UnityEngine.Color32[] _Color4 = this._Color

		    _Mesh2.colors32 = _Color4
		    UnityEngine.Mesh _Mesh3 = this._Mesh
		    UnityEngine.Vector2[] vector2Array10 = this._UV

		    _Mesh3.uv = vector2Array10
		    UnityEngine.Mesh _Mesh4 = this._Mesh
		    System.Int32 2 = 2

		    _Mesh4.SetIndices()
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Void UpdateTrailMeshNative(System.Single time, ProjectM.Presentation.Trails.ParticleArrayData& particles, ProjectM.Presentation.Trails.UVMode uvMode, ProjectM.Presentation.Trails.UVRect uvRect, System.Single lifetime)
		System.Int32 local6 = uvMode.value__
		ulong local7 = 0
		System.Int32 particlesAlive = particles.ParticlesAlive
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 minIndex = particles.MinIndex

		if (local6 != 2)

		    if (local6 != 3)
		        ulong local11 = 0

		        if (particlesAlive <= 0)
                    goto INSN_182C3DCA5
                endif

		        if (local6 != 1)

		            if (local6 == 3)

		                System.Single single = UnityEngine.Mathf.Lerp()
		                UnityEngine.Vector2[] vector2Array = this._UV
		                vector2Array[0] = constant22
		                vector2Array[0] = single
		                UnityEngine.Vector2[] vector2Array2 = this._UV

		                System.Single single2 = UnityEngine.Mathf.Lerp()
		                System.Int32 1 = 1
		                vector2Array2[0] = single2
		                vector2Array2[0] = single
		                UnityEngine.Vector2[] vector2Array3 = this._UV
		                System.Int32 2 = 2
		            else
		                System.Int32 0 = 0
		                System.Int64 local20 = minIndex * 52

		                System.Single single3 = UnityEngine.Mathf.Lerp(local20, time, time) //(Single a, Single b, Single t)
		                UnityEngine.Vector2[] vector2Array4 = this._UV
		                vector2Array4[0] = constant33
		                vector2Array4[0] = single3
		                UnityEngine.Vector2[] vector2Array5 = this._UV

		                System.Single single4 = UnityEngine.Mathf.Lerp()
		                System.Int32 1 = 1
		                vector2Array5[0] = single4
		                vector2Array5[0] = single3
		                UnityEngine.Vector2[] vector2Array6 = this._UV
		                System.Int32 2 = 2
		            endif
                    
		            vector2Array6[0] = single3
		            vector2Array6[0] = constant38
		        endif
                
		        local7 += 3
		        local11 += 1
		    endwhile
            
		    goto INSN_182C3DAC8
            
		else
		    UnityEngine.Vector2[] vector2Array7 = this._UV

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Vector2>()

		    INSN_182C3DCA5:
		endif
        
		ProjectM.Presentation.Trails.ParticlePositionData[] positionData = particles.PositionData

		System.IntPtr intPtr2 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<ProjectM.Presentation.Trails.ParticlePositionData>()
		UnityEngine.Vector3[] _Vertices = this._Vertices

		System.IntPtr intPtr3 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Vector3>()
		System.Int32 _MaxParticleCount = this._MaxParticleCount
		UnityEngine.Color32[] color = particles.Color

		System.IntPtr intPtr4 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Color32>()
		UnityEngine.Color32[] _Color = this._Color
		intPtr2 = intPtr4

		System.IntPtr intPtr5 = System.Runtime.InteropServices.Marshal.UnsafeAddrOfPinnedArrayElement<UnityEngine.Color32>()
		intPtr3 = intPtr5
		UnityEngine.Mesh _Mesh = this._Mesh
		UnityEngine.Vector3[] _Vertices2 = this._Vertices

		_Mesh.vertices = _Vertices2
		UnityEngine.Mesh _Mesh2 = this._Mesh
		UnityEngine.Color32[] _Color2 = this._Color

		_Mesh2.colors32 = _Color2
		UnityEngine.Mesh _Mesh3 = this._Mesh
		UnityEngine.Vector2[] vector2Array8 = this._UV

		_Mesh3.uv = vector2Array8
		UnityEngine.Mesh _Mesh4 = this._Mesh

		_Mesh4.set_bounds()

		if (this._MadeQuads != False)
            goto INSN_182C3E03F
        endif
		UnityEngine.Mesh _Mesh5 = this._Mesh
		ulong local57 = 0

		System.Int32 vertexCount = _Mesh5.vertexCount

		if (intPtr3 <= 0)
            goto INSN_182C3E014
        endif
		System.Int32 4 = 4
		System.Int32[] _Quads = this._Quads
		_Quads[0] = vertexCount
		System.Int32[] _Quads2 = this._Quads
		System.Int32 1 = 1
		_Quads2[0] = 
		System.Int32[] _Quads3 = this._Quads
		System.Int32 2 = 2
		_Quads3[0] = 4
		System.Int32[] _Quads4 = this._Quads
		System.Int32 3 = 3
		_Quads4[0] = _Quads3
		System.Int32[] _Quads5 = this._Quads
		local57 += 4
		_Quads5[0] = 
		System.Int32[] _Quads6 = this._Quads
		local57 += 5
		_Quads6[0] = _Quads5
		System.Int32[] _Quads7 = this._Quads
		local57 += 6
		_Quads7[0] = _Quads5
		System.Int32 7 = 7
		System.Int32[] _Quads8 = this._Quads
		_Quads8[0] = 4
		 += 3

		INSN_182C3E014:
		UnityEngine.Mesh _Mesh6 = this._Mesh
		System.Int32[] _Quads9 = this._Quads
		ulong local69 = 0
		System.Int32 2 = 2

		_Mesh6.SetIndices(_Quads9, 2, local69, local71) //(Int32[] indices, MeshTopology topology, Int32 submesh, Boolean calculateBounds)
		this._MadeQuads = True

		INSN_182C3E03F:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailMesh
	static System.Void .cctor()


