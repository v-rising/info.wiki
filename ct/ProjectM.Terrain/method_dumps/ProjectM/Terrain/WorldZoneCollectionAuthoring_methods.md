Type: WorldZoneCollectionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldZoneCollectionAuthoring
	static UnityEngine.Matrix4x4 CalculateMapProjectionMatrix(Unity.Mathematics.int2 chunkStart, Unity.Mathematics.int2 chunkCount)
		ulong local2 = 0
		ulong local3 = 0
		il2cppMethodInfo += chunkCount
		System.Single local6 =  * 0.5
		System.Single local7 =  * 0.5

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single = one.z

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Matrix4x4 inverse = .inverse

		UnityEngine.Matrix4x4 matrix4x42 = UnityEngine.Matrix4x4.Scale()
		System.Single single2 = matrix4x42.m03

		UnityEngine.Matrix4x4 matrix4x43 = UnityEngine.Matrix4x4.op_Multiply()
		single2 = local6

		UnityEngine.Matrix4x4 matrix4x44 = UnityEngine.Matrix4x4.Ortho(100, single2, local6, local7, local7, local2) //(Single left, Single right, Single bottom, Single top, Single zNear, Single zFar)

		UnityEngine.Matrix4x4 matrix4x45 = UnityEngine.Matrix4x4.op_Multiply()
		System.Single single3 = matrix4x45.m01
		chunkStart.x = constant20
		System.Single single4 = matrix4x45.m02
		chunkStart. = single3
		System.Single single5 = matrix4x45.m03
		chunkStart. = single4
		chunkStart. = single5
		return chunkStart



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldZoneCollectionAuthoring
	System.Void .ctor()

		base..ctor()
		return


