Type: SceneryBlockerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SceneryBlockerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single single = this.Center.z

		[instruction error - managed method being called is null]
		  = single.
		System.Single single2 = this.Center.z
		ulong local8 = 0

		[instruction error - managed method being called is null]
		  = single2.

		System.Boolean boolean = .AddComponentData<ProjectM.Terrain.SceneryObjectBlocker>(entity, local8) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SceneryBlockerAuthoring
	System.Void OnDrawGizmosSelected()
		ulong local1 = 0

		[instruction error - managed method being called is null]

		if ( != 0)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		    System.Single single = localToWorldMatrix.m01
		    System.Single single2 = localToWorldMatrix.m02
		    System.Single single3 = localToWorldMatrix.m03

		    UnityEngine.Gizmos.set_matrix()
		    System.Single single4 = this.Size.z
		    System.Single single5 = this.Center.z

		    UnityEngine.Gizmos.DrawWireCube()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SceneryBlockerAuthoring
	System.Void .ctor()

		base..ctor()
		return


