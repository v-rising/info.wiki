Type: DrawColoredGridSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DrawColoredGridSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGrid>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGridBuffer>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant18

		UnityEngine.Material material = UnityEngine.Resources.Load<UnityEngine.Material>("TilesAndGrid") //(String path)
		UnityEngine.Material material2 = new UnityEngine.Material()

		material2..ctor(material) //(Material source)
		this._Material = material2
		UnityEngine.Material _Material = this._Material
		UnityEngine.Texture2D _Texture = this._Texture

		_Material.SetTexture("_MainTex", _Texture) //(String name, Texture value)
		ulong local11 = 0

		UnityEngine.Mesh mesh = ProjectM.DrawColoredGridSystem.CreateMesh()
		this._Mesh = mesh
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawColoredGridSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.DrawGridBuffer> buffer = .GetBuffer<ProjectM.DrawGridBuffer>()

		Unity.Entities.DynamicBuffer`1<UnityEngine.Color32> dynamicBuffer = .Reinterpret<UnityEngine.Color32>()

		Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.DrawGrid componentData = .GetComponentData<ProjectM.DrawGrid>()

		if (constant27 > 0)
		    Unity.Mathematics.float3 position = componentData.Position
		    System.Single single = componentData.FadeOutPosition.y
		    System.Single gridThickness = componentData.CustomSettings.GridThickness
		    System.Single gridSpacing = componentData.CustomSettings.GridSpacing
		    System.Boolean hasCustomSettings = componentData.HasCustomSettings

		    this.UpdateIt()
		endif
        
		throw new System.MissingMethodException()

		if (constant32 != 0)
            goto INSN_183B696F9
        endif
		return

		INSN_183B696F9:



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawColoredGridSystem
	System.Void UpdateIt(Unity.Collections.NativeArray`1<UnityEngine.Color32> colorBuffer, ProjectM.DrawGrid showgrid)

		Unity.Mathematics.int2 size = showgrid.GetSize()

		System.Int32 totalTiles = showgrid.GetTotalTiles()
		UnityEngine.Texture2D _Texture = this._Texture
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Texture, local9) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Texture2D _Texture2 = this._Texture

		    System.Int32 width = _Texture2.width

		    if (width == size)
		        UnityEngine.Texture2D _Texture3 = this._Texture

		        System.Int32 height = _Texture3.height

		        if (height == )
                    goto INSN_183B699B0
                endif
		    endif
            
		    UnityEngine.Texture2D _Texture4 = this._Texture
		    ulong local17 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_Texture4, local17) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_183B69937
            endif
		    UnityEngine.Texture2D _Texture5 = this._Texture

		    UnityEngine.Object.Destroy(_Texture5) //(Object obj)

		    INSN_183B69937:
		    UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()
		    System.Int32 local22 = size.x

		    texture2D..ctor()
		    this._Texture = texture2D
		    UnityEngine.Texture2D _Texture6 = this._Texture
		    ulong local27 = 0

		    _Texture6.filterMode = local27
		    UnityEngine.Material _Material = this._Material
		    UnityEngine.Texture2D _Texture7 = this._Texture

		    _Material.SetTexture("_MainTex", _Texture7) //(String name, Texture value)

		    INSN_183B699B0:
		    UnityEngine.Texture2D _Texture8 = this._Texture

		    Unity.Collections.NativeArray`1<UnityEngine.Color32> rawTextureData = .GetRawTextureData<UnityEngine.Color32>()

		    if (rawTextureData != )
                goto INSN_183B69EE8
            endif
		    Unity.Mathematics.float3 position = showgrid.Position
		    System.Boolean hasCustomSettings = showgrid.HasCustomSettings
		    System.Single single = showgrid.FadeOutPosition.y

		    if (hasCustomSettings == False)
                goto INSN_183B69A70
            endif
		    Unity.Mathematics.float3 position2 = showgrid.Position
		    System.Single single2 = showgrid.FadeOutPosition.y

		    INSN_183B69A70:
		    ProjectM.TileShaderSettings default = ProjectM.TileShaderSettings.Default
		      = .
		      = .
		    UnityEngine.Material _Material2 = this._Material

		    _Material2.SetFloat()
		    UnityEngine.Material _Material3 = this._Material

		    _Material3.SetFloat()
		    UnityEngine.Material _Material4 = this._Material

		    _Material4.SetFloat()
		    UnityEngine.Material _Material5 = this._Material

		    [instruction error - managed method being called is null]
		      = .

		    UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit()

		    _Material5.SetVector()
		    UnityEngine.Material _Material6 = this._Material

		    _Material6.SetColor()
		    Unity.Mathematics.float3 position3 = showgrid.Position
		    System.Single single3 = showgrid.FadeOutPosition.y
		    UnityEngine.Material _Material7 = this._Material
		    ulong local65 = 0

		    _Material7.SetFloat("_GridOpacityMultiplier", local65) //(String name, Single value)
		    System.Single single4 = showgrid.FadeOutPosition.y
		    System.Boolean hasCustomSettings2 = showgrid.HasCustomSettings
		    Unity.Mathematics.float3 position4 = showgrid.Position
		    UnityEngine.Material _Material8 = this._Material

		    [instruction error - managed method being called is null]
		      = hasCustomSettings2.

		    UnityEngine.Vector4 vector42 = UnityEngine.Vector4.op_Implicit()

		    _Material8.SetVector()
		    System.Single single5 = showgrid.FadeOutPosition.y
		    UnityEngine.Material _Material9 = this._Material
		    System.Single local80 =  * 0.6

		    _Material9.SetFloat("_FadeOutInner", local80) //(String name, Single value)
		    System.Single single6 = showgrid.FadeOutPosition.y
		    UnityEngine.Material _Material10 = this._Material

		    _Material10.SetFloat()
		    System.Boolean hasCustomSettings3 = showgrid.HasCustomSettings
		    UnityEngine.Material _Material11 = this._Material
		    ulong local87 = 0

		    _Material11.SetFloat("_FadeOutMultiplier", local87) //(String name, Single value)

		    colorBuffer.CopyTo()
		    UnityEngine.Texture2D _Texture9 = this._Texture

		    _Texture9.Apply()
		    System.Int32 local93 = size.x

		    System.Single single7 = ProjectM.Tiles.SpaceConversion.TileToLocal(local93) //(Int32 value)
		    System.Int32 local96 = size.x

		    System.Single single8 = ProjectM.Tiles.SpaceConversion.TileToLocal(local96) //(Int32 value)

		    [instruction error - managed method being called is null]
		      = hasCustomSettings3.

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		    single8 = single7

		    [instruction error - managed method being called is null]
		    ulong local103 = 0
		    System.Single single9 = identity.z

		    UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()
		    ulong local107 = 0
		    UnityEngine.Mesh _Mesh = this._Mesh
		    UnityEngine.Material _Material12 = this._Material

		    System.Int32 int32 = UnityEngine.LayerMask.NameToLayer("Default") //(String layerName)

		    UnityEngine.Graphics.DrawMesh(_Mesh, local107, _Material12, int32) //(Mesh mesh, Matrix4x4 matrix, Material material, Int32 layer)
		    return
		    throw new System.NullReferenceException()

		    INSN_183B69EE8:

		    System.String string = _Mesh.ToString()
		    System.Int32 m_Length = colorBuffer.m_Length

		    System.String string2 = m_Length.ToString()

		    System.String string3 = System.String.Concat("textureData array is not the same as colorBuffer.Length! textureData.Length: ", string, ", colorBuffer.Length: ", string2) //(String str0, String str1, String str2, String str3)
		    System.Exception exception = new System.Exception()

		    exception..ctor(string3) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawColoredGridSystem
	static UnityEngine.Mesh CreateMesh()
		UnityEngine.Mesh mesh = new UnityEngine.Mesh()

		mesh..ctor()
		UnityEngine.Vector3[] local2 = new UnityEngine.Vector3[4]
		local2[1] = local2
		local2[2] = local2
		local2[4] = local2
		local2[5] = local2

		mesh.vertices = local2
		System.Int32[] local4 = new System.Int32[6]
		ulong local5 = 0
		local4[0] = local5
		local4[0] = 2
		local4[1] = 1
		local4[1] = 2
		local4[2] = 3
		local4[2] = 1

		mesh.triangles = local4
		System.Int32 4 = 4
		UnityEngine.Vector3[] local7 = new UnityEngine.Vector3[0]

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		local7[1] = single

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		System.Single single2 = up2.z
		local7[2] = single2

		UnityEngine.Vector3 up3 = UnityEngine.Vector3.up
		System.Single single3 = up3.z
		local7[4] = single3

		UnityEngine.Vector3 up4 = UnityEngine.Vector3.up
		System.Single single4 = up4.z
		local7[5] = single4

		mesh.normals = local7
		System.Int32 4 = 4
		UnityEngine.Vector2[] local21 = new UnityEngine.Vector2[0]
		local21[0] = local5
		local21[1] = 1065353216
		local21[2] = local5
		local21[2] = 1065353216
		local21[3] = 1065353216
		local21[3] = 1065353216

		mesh.uv = local21
		return mesh
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawColoredGridSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawColoredGridSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


