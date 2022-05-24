Type: VectorOnScreenWidget


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.VectorOnScreenWidget
	System.Void .ctor(System.String name, UnityEngine.Vector2 vector, System.Single size, UnityEngine.Color color)

		base..ctor()
		this.Vector = vector
		this.Size = size
		this.Color = vector
		this.Vector.y = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.VectorOnScreenWidget
	System.Void SetData(UnityEngine.Vector2 direction)
		this.Vector = direction
		this.Vector.y = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.VectorOnScreenWidget
	UnityEngine.Rect DrawOnScreen(UnityEngine.Rect rect, System.Single z)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = rect.
		ulong local5 = 0

		UnityEngine.Material lineMaterial = ProjectM.StunDebug.DebugWidget.LineMaterial
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(lineMaterial, local8) //(Object x, Object y)

		if (boolean == False)
		    ulong local10 = 0

		    UnityEngine.Material lineMaterial2 = ProjectM.StunDebug.DebugWidget.LineMaterial
		    ulong local13 = 0

		    System.Boolean boolean2 = lineMaterial2.SetPass(local13) //(Int32 pass)
		    System.Int32 1 = 1

		    UnityEngine.GL.Begin(1) //(Int32 mode)

		    UnityEngine.Color black = UnityEngine.Color.black

		    UnityEngine.GL.Color()

		    UnityEngine.GL.Vertex3()

		    UnityEngine.GL.Vertex3()

		    UnityEngine.GL.Vertex3()

		    UnityEngine.GL.Vertex3()

		    UnityEngine.GL.Vertex3()

		    UnityEngine.GL.Vertex3()

		    UnityEngine.GL.Vertex3()

		    UnityEngine.GL.Vertex3()
		      = rect.

		    UnityEngine.GL.Color()
		      = rect.
		    System.Single local30 =  * 0.5
		    System.Single local32 =  * 0.5
		      = rect.
		      = rect.

		    UnityEngine.GL.Vertex3(local30, local30, z) //(Single x, Single y, Single z)

		    UnityEngine.GL.Vertex3(local30, local30, z) //(Single x, Single y, Single z)
		    ulong local34 = 0

		    UnityEngine.GL.End()
		    ulong local35 = 0

		    [instruction error - managed method being called is null]
		else
		    ulong local36 = 0

		    [instruction error - managed method being called is null]
		endif
        
		this. = local36
		return this
		throw new System.NullReferenceException()


