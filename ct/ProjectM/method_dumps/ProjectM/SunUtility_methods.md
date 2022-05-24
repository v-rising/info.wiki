Type: SunUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.SunUtility
	static Unity.Mathematics.float3 GetPos(Unity.Mathematics.float3 relativeTo, ProjectM.Sun sun)

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z

		[instruction error - managed method being called is null]
		  = single.
		  =  * .
		  =  * .
		  =  * .
		  =  * .
		  = single.
		  = sun.
		  = sun.
		relativeTo.z = Math
		return relativeTo



	Generated Pseudocode:

	Declaring Type: ProjectM.SunUtility
	static System.Boolean RaycastTo(Unity.Mathematics.float3 pos, ProjectM.Sun sun, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.Physics.CollisionFilterFlags collidesWith, Unity.Physics.RaycastHit& result)
		System.UInt32 local5 = collidesWith.value__
		  = sun.
		System.Single single = pos.z

		Unity.Physics.RaycastInput ray = ProjectM.SunUtility.GetRay()
		  = ray.
		System.Single single2 = ray.Ray.m_Displacement.z
		Unity.Physics.QueryContext queryContext = ray.QueryContext
		System.UInt32 numColliderKeyBits = ray.QueryContext.NumColliderKeyBits
		  = ray.
		  = ray.

		System.Boolean boolean = ProjectM.Physics.Raycasting.Single()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.SunUtility
	static System.Boolean RunRaycastTo(Unity.Mathematics.float3 pos, ProjectM.Sun sun, ProjectM.CollisionSystem collisionSystem, ProjectM.Physics.CollisionFilterFlags collidesWith, Unity.Physics.RaycastHit& result)
		System.UInt32 local5 = collidesWith.value__
		  = sun.
		System.Single single = pos.z

		Unity.Physics.RaycastInput ray = ProjectM.SunUtility.GetRay()
		  = ray.
		System.Single single2 = ray.Ray.m_Displacement.z
		Unity.Physics.QueryContext queryContext = ray.QueryContext
		System.UInt32 numColliderKeyBits = ray.QueryContext.NumColliderKeyBits
		  = ray.
		  = ray.

		System.Boolean boolean = ProjectM.Physics.Raycasting.RunSingle()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.SunUtility
	static Unity.Physics.RaycastInput GetRay(Unity.Mathematics.float3 pos, ProjectM.Sun sun, ProjectM.Physics.CollisionFilterFlags collidesWith)
		  = collidesWith.
		  = sun.

		Unity.Mathematics.float3 pos = ProjectM.SunUtility.GetPos()
		System.Single single = pos.z
		  = sun.

		Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		  = ray.
		pos.x = constant16
		System.Single single2 = ray.Ray.m_Displacement.z
		pos. = 
		Unity.Physics.QueryContext queryContext = ray.QueryContext
		pos. = single2
		System.UInt32 numColliderKeyBits = ray.QueryContext.NumColliderKeyBits
		pos. = queryContext
		  = ray.
		pos. = numColliderKeyBits
		  = ray.
		pos. = queryContext
		pos. = numColliderKeyBits
		return pos


