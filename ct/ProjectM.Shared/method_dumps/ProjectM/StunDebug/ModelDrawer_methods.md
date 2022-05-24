Type: ModelDrawer


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.ModelDrawer
	System.Void CleanUp()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<UnityEngine.Camera> _Cameras = this._Cameras

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local1, local8) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Rendering.CommandBuffer _CommandBuffer = this._CommandBuffer

		        if (_CommandBuffer != 0)
		            System.Int32 11 = 11

		            local1.RemoveCommandBuffer(11, _CommandBuffer) //(CameraEvent evt, CommandBuffer buffer)
		        endif
                

		        .Dispose()

		        if (local12 != 0)
                    goto INSN_182596588
                endif

		        .Clear()

		        .Clear()
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182596588:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.ModelDrawer
	System.Void Draw(UnityEngine.Camera camera)
		System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData> _ModelsToDraw = this._ModelsToDraw

		this.DrawModels(_ModelsToDraw, camera) //(List`1 drawData, Camera camera)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.ModelDrawer
	System.Void DrawSphere(UnityEngine.Vector3 position, System.Single radius, UnityEngine.Color color)
		System.Single single = position.z

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single2 = one.z
		System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData> _ModelsToDraw = this._ModelsToDraw
		single2 = radius

		_ModelsToDraw.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.ModelDrawer
	System.Void DrawWireSphere(UnityEngine.Vector3 position, System.Single radius, UnityEngine.Color color)
		System.Single single = position.z

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single2 = one.z
		System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData> _ModelsToDraw = this._ModelsToDraw
		single2 = radius

		_ModelsToDraw.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.ModelDrawer
	System.Void DrawCube(UnityEngine.Vector3 position, UnityEngine.Vector3 scale, UnityEngine.Color color)
		System.Single single = position.z

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData> _ModelsToDraw = this._ModelsToDraw
		System.Single single2 = scale.z

		_ModelsToDraw.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.ModelDrawer
	System.Void DrawModels(System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData> drawData, UnityEngine.Camera camera)
		. = 18446744073709551614
		System.Int32 80 = 80
		ulong local4 = 0

		if ( > local4)
		    UnityEngine.Rendering.CommandBuffer commandBuffer = new UnityEngine.Rendering.CommandBuffer()

		    commandBuffer..ctor()
		    this._CommandBuffer = commandBuffer

		    .name = "DrawDebug"
		    UnityEngine.MaterialPropertyBlock materialPropertyBlock = new UnityEngine.MaterialPropertyBlock()

		    materialPropertyBlock..ctor()
		    this._Block = materialPropertyBlock
		    System.Collections.Generic.List`1<UnityEngine.Camera> _Cameras = this._Cameras

		    _Cameras.Add(camera) //(T item)
		    System.Int32 11 = 11

		    camera.AddCommandBuffer()

		    UnityEngine.GameObject gameObject = UnityEngine.Resources.Load<UnityEngine.GameObject>("Debug/SpherePrefab") //(String path)

		    UnityEngine.MeshFilter component = gameObject.GetComponent<UnityEngine.MeshFilter>()

		    UnityEngine.Mesh sharedMesh = component.sharedMesh

		    UnityEngine.MeshRenderer component2 = gameObject.GetComponent<UnityEngine.MeshRenderer>()

		    UnityEngine.Material sharedMaterial = component2.GetSharedMaterial()

		    UnityEngine.GameObject gameObject2 = UnityEngine.Resources.Load<UnityEngine.GameObject>("Debug/WireSpherePrefab") //(String path)

		    UnityEngine.MeshFilter component3 = gameObject2.GetComponent<UnityEngine.MeshFilter>()

		    UnityEngine.Mesh sharedMesh2 = component3.sharedMesh

		    UnityEngine.GameObject gameObject3 = UnityEngine.Resources.Load<UnityEngine.GameObject>("Debug/CubePrefab") //(String path)

		    UnityEngine.MeshFilter component4 = gameObject3.GetComponent<UnityEngine.MeshFilter>()

		    UnityEngine.Mesh sharedMesh3 = component4.sharedMesh

		    component4.Clear()

		    component4.Clear()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		    T current = enumerator.current
		      = enumerator.
		      = enumerator.
		      = enumerator.

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        .SetColor()

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()

		        if (current != 0)

		            if (current != 0)
		            else
		            else
		            endif
                    
		            System.Single single = matrix4x4.m01
		            System.Single single2 = matrix4x4.m02
		            System.Single single3 = matrix4x4.m03

		            .DrawMesh()
		        endif
                

		        .Dispose()

		        if (local48 != 0)
                    goto INSN_182596BD1
                endif
		    endif
            
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182596BD1:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.ModelDrawer
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData> list = new System.Collections.Generic.List`1<ProjectM.StunDebug.ModelDrawer/ModelData>()

		list..ctor()
		this._ModelsToDraw = list
		System.Collections.Generic.List`1<UnityEngine.Camera> list2 = new System.Collections.Generic.List`1<UnityEngine.Camera>()

		list2..ctor()
		this._Cameras = list2

		base..ctor()
		return


