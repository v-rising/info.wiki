Type: PlaneHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.PlaneHelper
	static System.Double ClassifyPoint(Unity.Mathematics.float3& point, ProjectM.Shared.Mathematics.Plane& plane)
		System.Single single = point.y
		System.Single local3 = single * plane.Normal.y
		Unity.Mathematics.float3 normal = plane.Normal
		System.Single local5 = normal * point.x
		System.Single single2 = point.z
		System.Single local7 = single2 * plane.Normal.z
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.PlaneHelper
	static System.Double PerpendicularDistance(Unity.Mathematics.float3& point, ProjectM.Shared.Mathematics.Plane& plane)
		System.Single single = point.y
		return single



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Mathematics.PlaneHelper
	System.Void .ctor()

		base..ctor()
		return


