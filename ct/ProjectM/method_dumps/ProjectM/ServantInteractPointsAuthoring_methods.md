Type: ServantInteractPointsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantInteractPointsAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.ServantInteractPoint[] componentsInChildren = base.GetComponentsInChildren<ProjectM.ServantInteractPoint>()
		System.Int32 length = componentsInChildren.Length

		if (length != 0)
		    ProjectM.ServantInteractPoint local7 = componentsInChildren[0]

		    UnityEngine.GameObject gameObject = local7.gameObject

		    UnityEngine.Transform transform = gameObject.transform

		    UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		    System.Single single = localToWorldMatrix.m01

		    UnityEngine.Transform transform2 = base.transform

		    UnityEngine.Matrix4x4 localToWorldMatrix2 = .localToWorldMatrix

		    UnityEngine.Matrix4x4 inverse = .inverse

		    UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.op_Multiply()
		    System.Single single2 = matrix4x4.m01
		    System.Single single3 = matrix4x4.m02
		    System.Single single4 = matrix4x4.m03

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		    Unity.Mathematics.float4 float4 = float4x4.c1
		    Unity.Mathematics.float4 float42 = float4x4.c2
		    Unity.Mathematics.float4 float43 = float4x4.c3

		    System.Boolean boolean = .AddComponentData<ProjectM.ServantInteractPointLocalTransform>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantInteractPointsAuthoring
	System.Void .ctor()

		base..ctor()
		return


