Type: MeshGizmo


	Generated Pseudocode:

	Declaring Type: ProjectM.MeshGizmo
	System.Void OnDrawGizmos()
		UnityEngine.Mesh[] meshGizmosToDraw = this.MeshGizmosToDraw
		ulong local3 = 0

		while (local3 < meshGizmosToDraw.Length)
		    UnityEngine.Mesh mesh = meshGizmosToDraw[local3]
		    ulong local6 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(mesh, local6) //(Object x, Object y)

		    if (boolean != False)
		        UnityEngine.Color colorOfGizmos = this.ColorOfGizmos

		        UnityEngine.Gizmos.color = colorOfGizmos
		        UnityEngine.Mesh[] meshGizmosToDraw2 = this.MeshGizmosToDraw
		        UnityEngine.Mesh mesh2 = meshGizmosToDraw2[local3]

		        UnityEngine.Transform transform = base.transform

		        UnityEngine.Vector3 position = this.position
		        System.Single single = position.z

		        UnityEngine.Transform transform2 = base.transform

		        UnityEngine.Quaternion rotation = this.rotation

		        UnityEngine.Transform transform3 = base.transform

		        UnityEngine.Vector3 localScale = this.localScale

		        UnityEngine.Transform transform4 = base.transform

		        UnityEngine.Vector3 localScale2 = .localScale

		        UnityEngine.Transform transform5 = base.transform

		        UnityEngine.Vector3 localScale3 = this.localScale
		        System.Single single2 = localScale3.z
		        System.Single local36 = colorOfGizmos * this.GizmoScaleMod.z

		        UnityEngine.Gizmos.DrawMesh()
		    endif
            
		    UnityEngine.Mesh[] meshGizmosToDraw3 = this.MeshGizmosToDraw
		    local3 += 1
		endwhile
        
		UnityEngine.Mesh local39 = meshGizmosToDraw3[0]
		ulong local41 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local39, local41) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182F044BE
        endif

		UnityEngine.Color color = UnityEngine.Gizmos.color
		ulong local45 = 0
		ulong local48 = 0

		[instruction error - managed method being called is null]

		UnityEngine.Gizmos.color = local48

		UnityEngine.Transform transform6 = base.transform

		UnityEngine.Vector3 position2 = this.position
		System.Single single3 = position2.z
		UnityEngine.Mesh[] meshGizmosToDraw4 = this.MeshGizmosToDraw
		UnityEngine.Mesh local56 = meshGizmosToDraw4[0]

		UnityEngine.Bounds bounds = this.bounds

		UnityEngine.Vector3 size = this.size
		System.Single single4 = size.z

		UnityEngine.Gizmos.DrawCube()

		UnityEngine.Gizmos.set_color()

		INSN_182F044BE:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MeshGizmo
	System.Void .ctor()
		this.GizmoScaleMod.z = local2

		base..ctor()
		return


