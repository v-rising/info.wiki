Type: CanvasMesh


	Generated Pseudocode:

	Declaring Type: CanvasMesh
	System.Void OnPopulateMesh(UnityEngine.UI.VertexHelper vh)
		ulong local2 = 0

		vh.Clear()
		UnityEngine.Mesh mesh = this.Mesh
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(mesh, local6) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Mesh mesh2 = this.Mesh

		    UnityEngine.Vector3[] vertices = mesh2.vertices
		    UnityEngine.Mesh mesh3 = this.Mesh

		    UnityEngine.Vector2[] uv = mesh3.uv
		    System.Int32 length = vertices.Length

		    if (uv.Length < length)
		        UnityEngine.Vector2[] local15 = new UnityEngine.Vector2[length]
		    endif
            
		    UnityEngine.Mesh mesh4 = this.Mesh

		    UnityEngine.Bounds bounds = mesh3.bounds

		    UnityEngine.Vector3 min = .min
		    System.Single single = min.z
		    UnityEngine.Mesh mesh5 = this.Mesh

		    UnityEngine.Bounds bounds2 = .bounds

		    UnityEngine.Vector3 size = .size
		    System.Single single2 = size.z
		    ulong local30 = 0
		    System.Int32 length2 = vertices.Length

		    if (local30 >= length2)
                goto INSN_180FBCEFE
            endif
		    System.Int32 0 = 0

		    UnityEngine.RectTransform rectTransform = base.rectTransform

		    UnityEngine.Vector2 pivot = rectTransform.pivot

		    UnityEngine.RectTransform rectTransform2 = base.rectTransform

		    UnityEngine.Rect rect = this.rect

		    UnityEngine.Vector2 size2 = .size

		    UnityEngine.Color color = .color

		    UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		    System.Int32 local50 = color32.rgba
		    UnityEngine.Vector2 vector2 = uv[local30]

		    UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit()
		    ulong local54 = 0

		    vh.AddVert()
		    local30 += 1

		    INSN_180FBCEFE:
		    UnityEngine.Mesh mesh6 = this.Mesh

		    System.Int32[] triangles = mesh6.triangles
		    System.Int32 length3 = triangles.Length

		    if (local54 >= length3)
                goto INSN_180FBCF74
            endif
		    System.Int32 1 = 1
		    System.Int32 2 = 2
		    System.Int32 int32 = triangles[]
		    System.Int32 int322 = triangles[]
		    System.Int32 int323 = triangles[local54]

		    vh.AddTriangle(int323, int322, int32) //(Int32 idx0, Int32 idx1, Int32 idx2)
		    local54 += 3
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: CanvasMesh
	UnityEngine.Vector3 TransformVertex(UnityEngine.Vector3 vertex)
		  = vertex.

		UnityEngine.Bounds bounds = this.bounds

		UnityEngine.Vector3 min = this.min
		  = vertex.

		UnityEngine.Bounds bounds2 = this.bounds

		UnityEngine.Vector3 size = this.size
		  = vertex.

		UnityEngine.Bounds bounds3 = this.bounds

		UnityEngine.Vector3 min2 = this.min
		  = vertex.

		UnityEngine.Bounds bounds4 = this.bounds

		UnityEngine.Vector3 size2 = this.size

		UnityEngine.RectTransform rectTransform = vertex.rectTransform

		UnityEngine.Vector2 pivot = rectTransform.pivot

		UnityEngine.RectTransform rectTransform2 = vertex.rectTransform

		UnityEngine.Rect rect = vertex.rect

		UnityEngine.Vector2 size3 = vertex.size

		UnityEngine.Transform transform = vertex.transform

		UnityEngine.Vector3 vector3 = vertex.TransformPoint()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CanvasMesh
	UnityEngine.Vector3 InverseTransformVertex(UnityEngine.Vector3 vertex)

		UnityEngine.Transform transform = vertex.transform

		UnityEngine.Vector3 vector3 = vertex.InverseTransformPoint()

		UnityEngine.RectTransform rectTransform = vertex.rectTransform

		UnityEngine.Rect rect = vertex.rect

		UnityEngine.Vector2 size = vertex.size

		UnityEngine.RectTransform rectTransform2 = vertex.rectTransform

		UnityEngine.Rect rect2 = vertex.rect

		UnityEngine.Vector2 size2 = vertex.size

		UnityEngine.RectTransform rectTransform3 = vertex.rectTransform
		ulong local22 = 0

		UnityEngine.Vector2 pivot = rectTransform3.pivot
		  = vertex.

		UnityEngine.Bounds bounds = rectTransform3.bounds

		UnityEngine.Vector3 size3 = rectTransform3.size
		  = vertex.

		UnityEngine.Bounds bounds2 = rectTransform3.bounds

		UnityEngine.Vector3 min = rectTransform3.min
		  = vertex.

		UnityEngine.Bounds bounds3 = rectTransform3.bounds

		UnityEngine.Vector3 min2 = rectTransform3.min
		System.Single single = min2.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CanvasMesh
	System.Void .ctor()

		base..ctor()
		return


