Type: DebugWidget


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugWidget
	static UnityEngine.Material get_LineMaterial()
		UnityEngine.Material _LineMaterial = ProjectM.StunDebug.DebugWidget._LineMaterial
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_LineMaterial, local2) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Material material = UnityEngine.Resources.Load<UnityEngine.Material>("Debug/LineMaterial") //(String path)
		    ProjectM.StunDebug.DebugWidget._LineMaterial = material
		    UnityEngine.Material _LineMaterial2 = ProjectM.StunDebug.DebugWidget._LineMaterial
		    System.Int32 61 = 61

		    _LineMaterial2.hideFlags = 61
		endif
        
		UnityEngine.Material _LineMaterial3 = ProjectM.StunDebug.DebugWidget._LineMaterial
		return _LineMaterial3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugWidget
	System.Void DrawInWorld(UnityEngine.Camera camera)



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugWidget
	UnityEngine.Rect DrawOnScreen(UnityEngine.Rect rect, System.Single z)
		ulong local3 = 0
		this. = local3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugWidget
	System.Void .ctor()
		ulong local1 = 0

		this.DrawInWorld(local1) //(Camera camera)
		return


