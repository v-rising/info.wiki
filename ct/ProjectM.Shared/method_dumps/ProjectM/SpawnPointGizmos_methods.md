Type: SpawnPointGizmos


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointGizmos
	static System.Void DrawSpawnPoint(UnityEngine.Transform transform, UnityEngine.Vector3 localPosition, UnityEngine.Quaternion localRotation, UnityEngine.Color color, UnityEngine.Mesh optionalMesh, System.Single potionalMeshScale, System.Boolean wireFrame, System.Nullable`1<UnityEngine.Quaternion> overridenRotation)

		UnityEngine.Matrix4x4 matrix = UnityEngine.Gizmos.matrix

		UnityEngine.Quaternion rotation = .rotation

		if ( != 0)

		    T value = .Value
		endif
        
		System.Single single = localPosition.z

		UnityEngine.Vector3 vector3 = .TransformPoint()
		System.Single single2 = vector3.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single3 = one.z

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()

		if ( == 0)
            goto INSN_1822BC2CE
        endif

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)
            goto INSN_1822BC1FD
        endif

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single4 = zero.z

		UnityEngine.Gizmos.DrawWireCube()

		UnityEngine.Gizmos.DrawWireCube()

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Gizmos.DrawWireCube()

		INSN_1822BC1FD:

		UnityEngine.Matrix4x4 matrix2 = UnityEngine.Gizmos.matrix

		UnityEngine.Matrix4x4 matrix4x42 = UnityEngine.Matrix4x4.Scale()

		UnityEngine.Matrix4x4 matrix4x43 = UnityEngine.Matrix4x4.op_Multiply()

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Gizmos.DrawWireMesh()

		INSN_1822BC2CE:

		if ( == 4)
            goto INSN_1822BC2E5
        endif

		if ( != 0)
            goto INSN_1822BC2E5
        endif

		INSN_1822BC2E5:

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 != False)
            goto INSN_1822BC444
        endif

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single5 = zero2.z

		UnityEngine.Gizmos.DrawCube()

		UnityEngine.Gizmos.DrawCube()

		UnityEngine.Gizmos.DrawSphere()

		UnityEngine.Gizmos.DrawCube()

		INSN_1822BC444:

		UnityEngine.Matrix4x4 matrix3 = UnityEngine.Gizmos.matrix

		UnityEngine.Matrix4x4 matrix4x44 = UnityEngine.Matrix4x4.Scale()

		UnityEngine.Matrix4x4 matrix4x45 = UnityEngine.Matrix4x4.op_Multiply()

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Gizmos.DrawMesh()

		UnityEngine.Gizmos.set_color()

		UnityEngine.Gizmos.set_matrix()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointGizmos
	static System.Void DrawLimitedSpawnPoint(UnityEngine.Transform transform, UnityEngine.Vector3 localPosition, UnityEngine.Quaternion localRotation, UnityEngine.Color color, System.Boolean wireFrame, System.Nullable`1<UnityEngine.Quaternion> overridenRotation)

		UnityEngine.Matrix4x4 matrix = UnityEngine.Gizmos.matrix

		UnityEngine.Quaternion rotation = .rotation

		if ( != 0)

		    T value = .Value
		endif
        
		System.Single single = localPosition.z

		UnityEngine.Vector3 vector3 = .TransformPoint()
		System.Single single2 = vector3.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single3 = one.z

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()
		ulong local39 = 0

		if ( == local39)
            goto INSN_1822BB8E9
        endif

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Gizmos.DrawWireCube()

		INSN_1822BB8E9:

		UnityEngine.Gizmos.DrawSphere()

		UnityEngine.Gizmos.DrawCube()

		UnityEngine.Gizmos.set_color()

		UnityEngine.Gizmos.set_matrix()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointGizmos
	static System.Void DrawPathNode(UnityEngine.Transform transform, UnityEngine.Color color, System.Boolean wireFrame, System.Single sizeMultiplier)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z

		UnityEngine.Vector3 vector3 = .TransformPoint()
		System.Single single2 = vector3.z

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single3 = one.z
		ulong local16 = 0

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()
		System.Single single4 = matrix4x4.m01
		System.Single single5 = matrix4x4.m02
		System.Single single6 = matrix4x4.m03

		ProjectM.SpawnPointGizmos.DrawPathNode()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPointGizmos
	static System.Void DrawPathNode(UnityEngine.Matrix4x4 matrix, UnityEngine.Color color, System.Boolean wireFrame, System.Single sizeMultiplier)

		UnityEngine.Matrix4x4 matrix = UnityEngine.Gizmos.matrix
		System.Single single = matrix.m01
		System.Single single2 = matrix.m01

		UnityEngine.Gizmos.set_matrix()

		UnityEngine.Color color = UnityEngine.Gizmos.color

		UnityEngine.Gizmos.set_color()
		System.Single local18 = sizeMultiplier * 0.5
		System.Single local19 = sizeMultiplier * 0.1

		if (wireFrame != False)

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single3 = zero.z

		    UnityEngine.Gizmos.DrawWireCube()
		    System.Single local25 = sizeMultiplier * 0.2
		    local18 = sizeMultiplier
		    local18 = local25

		    UnityEngine.Gizmos.DrawWireCube()
		    local13 = local25

		    UnityEngine.Gizmos.DrawWireSphere()
		else

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single4 = zero2.z

		    UnityEngine.Gizmos.DrawCube()
		    System.Single local35 = sizeMultiplier * 0.2
		    local18 = sizeMultiplier
		    local18 = local35

		    UnityEngine.Gizmos.DrawCube()
		    local13 = local35

		    UnityEngine.Gizmos.DrawSphere()
		endif
        

		UnityEngine.Gizmos.set_color()

		UnityEngine.Gizmos.set_matrix()
		return


