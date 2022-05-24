Type: WorldMapPreviewComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldMapPreviewComponent
	System.Void UpdateEditorMaterialAndBindMap(ProjectM.Terrain.WorldZoneAuthoring zone)

		if (constant1 == 0)
		endif
        
		ProjectM.Terrain.MapMaker.MapMakerDefinition mapDefinition = zone.MapDefinition
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(mapDefinition, local4) //(Object x, Object y)

		if (boolean == False)
            goto INSN_182B2A077
        endif
		ProjectM.Terrain.MapMaker.MapMakerDefinition mapDefinition2 = zone.MapDefinition

		INSN_182B2A077:
		ulong local8 = 0
		System.Single local12 =  * 160
		System.Single local13 =  * 160

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single = float3.z

		[instruction error - managed method being called is null]
		Unity.Mathematics.int2 startChunk = zone.StartChunk
		  = single.

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld(startChunk) //(int2 tile)

		Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()
		System.Single single2 = float32.z

		[instruction error - managed method being called is null]
		  = single2.

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.MeshFilter component = gameObject.GetComponent<UnityEngine.MeshFilter>()
		this._PlaneMeshFilter = component
		UnityEngine.MeshFilter _PlaneMeshFilter = this._PlaneMeshFilter
		ulong local29 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_PlaneMeshFilter, local29) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182B2A3AE
        endif

		UnityEngine.Material material = UnityEngine.Resources.Load<UnityEngine.Material>("ChunkPreviewMaterial") //(String path)
		UnityEngine.Material material2 = new UnityEngine.Material()

		material2..ctor(material) //(Material source)
		this._PlaneMaterial = material2
		UnityEngine.Material _PlaneMaterial = this._PlaneMaterial
		System.Int32 52 = 52

		_PlaneMaterial.hideFlags = 52

		UnityEngine.GameObject gameObject2 = base.gameObject

		UnityEngine.MeshFilter meshFilter = gameObject2.AddComponent<UnityEngine.MeshFilter>()
		this._PlaneMeshFilter = meshFilter

		UnityEngine.Mesh mesh = this.CreatePlaneMesh()
		this._PlaneMesh = mesh
		UnityEngine.MeshFilter _PlaneMeshFilter2 = this._PlaneMeshFilter
		UnityEngine.Mesh _PlaneMesh = this._PlaneMesh

		_PlaneMeshFilter2.mesh = _PlaneMesh

		UnityEngine.GameObject gameObject3 = base.gameObject

		UnityEngine.MeshRenderer component2 = gameObject3.GetComponent<UnityEngine.MeshRenderer>()
		this._PlaneRenderer = component2
		UnityEngine.MeshRenderer _PlaneRenderer = this._PlaneRenderer
		ulong local49 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(_PlaneRenderer, local49) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_182B2A399
        endif

		UnityEngine.GameObject gameObject4 = base.gameObject

		UnityEngine.MeshRenderer meshRenderer = gameObject4.AddComponent<UnityEngine.MeshRenderer>()
		this._PlaneRenderer = meshRenderer

		INSN_182B2A399:
		UnityEngine.MeshRenderer _PlaneRenderer2 = this._PlaneRenderer
		UnityEngine.Material _PlaneMaterial2 = this._PlaneMaterial

		_PlaneRenderer2.SetMaterial(_PlaneMaterial2) //(Material m)

		INSN_182B2A3AE:
		UnityEngine.Material _PlaneMaterial3 = this._PlaneMaterial

		_PlaneMaterial3.mainTexture = local8
		UnityEngine.Material _PlaneMaterial4 = this._PlaneMaterial

		_PlaneMaterial4.SetTexture("_UnlitColorMap", local8) //(String name, Texture value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldMapPreviewComponent
	UnityEngine.Mesh CreatePlaneMesh(UnityEngine.Vector3 worldOffset, System.Single planeWidth, System.Single planeHeight)
		UnityEngine.Mesh mesh = new UnityEngine.Mesh()

		mesh..ctor()

		mesh.name = "ScriptedMesh"
		UnityEngine.Vector3[] local7 = new UnityEngine.Vector3[4]
		planeWidth = planeHeight
		local7[1] = local7
		planeWidth = planeHeight
		local7[2] = local7
		local7[4] = local7
		local7[5] = local7

		mesh.vertices = local7
		UnityEngine.Vector2[] local10 = new UnityEngine.Vector2[4]
		ulong local11 = 0
		local10[0] = local11
		local10[1] = local11
		local10[1] = 1065353216
		local10[2] = 1065353216
		local10[2] = 1065353216
		local10[3] = 1065353216

		mesh.uv = local10
		System.Int32[] local13 = new System.Int32[6]

		local13 = new System.Int32[] {0, 1, 2, 0, 2, 3}

		mesh.triangles = local13

		mesh.RecalculateNormals()
		return mesh
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldMapPreviewComponent
	System.Void .ctor()

		base..ctor()
		return


