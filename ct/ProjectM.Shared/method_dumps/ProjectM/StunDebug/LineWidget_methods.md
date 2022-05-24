Type: LineWidget


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LineWidget
	System.Void .ctor(System.String name, UnityEngine.Color color)

		base..ctor()
		this._Name = name
		this._Color = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LineWidget
	System.Void SetData(UnityEngine.Vector3 startPos, UnityEngine.Vector3 endPos)
		System.Single single = startPos.z
		this._StartPosition.z = single
		System.Single single2 = endPos.z
		this._EndPosition.z = single2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LineWidget
	UnityEngine.Rect DrawOnScreen(UnityEngine.Rect rect, System.Single z)
		  = rect.
		System.String empty = System.String.Empty

		System.Boolean boolean = System.String.op_Inequality()

		if (boolean == False)
		    ulong local6 = 0
		    this. = local6
		else

		    [instruction error - managed method being called is null]
		    ulong local8 = 0

		    System.Int32 height = UnityEngine.Screen.height

		    [instruction error - managed method being called is null]
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		      = rect.
		    ulong local13 = 0

		    UnityEngine.GUI.set_color()
		      = rect.

		    UnityEngine.GUI.Label(local11, local13) //(Rect position, String text)
		    this. = local11
		endif
        
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.LineWidget
	System.Void DrawInWorld(UnityEngine.Camera camera)
		ulong local2 = 0

		UnityEngine.Material lineMaterial = ProjectM.StunDebug.DebugWidget.LineMaterial
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lineMaterial, local5) //(Object x, Object y)

		if (boolean == False)
		    System.Int32 1 = 1

		    UnityEngine.GL.Begin(1) //(Int32 mode)
		    ulong local8 = 0

		    UnityEngine.GL.PushMatrix()
		    UnityEngine.Color _Color = this._Color

		    UnityEngine.GL.Color(_Color) //(Color c)
		    ulong local11 = 0

		    UnityEngine.Material lineMaterial2 = ProjectM.StunDebug.DebugWidget.LineMaterial
		    ulong local14 = 0

		    System.Boolean boolean2 = lineMaterial2.SetPass(local14) //(Int32 pass)
		    System.Single single = this._StartPosition.z

		    UnityEngine.Vector3 vector3 = .WorldToScreenPoint()
		    System.Single single2 = vector3.z
		    System.Single single3 = this._EndPosition.z

		    UnityEngine.Vector3 vector32 = .WorldToScreenPoint()
		    ulong local23 = 0

		    System.Single nearClipPlane = camera.nearClipPlane

		    UnityEngine.GL.Vertex3(nearClipPlane, local23, nearClipPlane) //(Single x, Single y, Single z)

		    UnityEngine.GL.Vertex3(nearClipPlane, nearClipPlane, nearClipPlane) //(Single x, Single y, Single z)
		    ulong local27 = 0

		    UnityEngine.GL.PopMatrix()
		    ulong local28 = 0

		    UnityEngine.GL.End()
		endif
        
		return
		throw new System.NullReferenceException()


