Type: CameraMathHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.CameraMathHelper
	static System.Single SuperSmoothLerp(System.Single pastSource, System.Single pastTarget, System.Single target, System.Single deltaTime, System.Single speed)
		pastTarget = deltaTime
		return pastSource



	Generated Pseudocode:

	Declaring Type: ProjectM.CameraMathHelper
	static UnityEngine.Vector3 SuperSmoothLerp(UnityEngine.Vector3 pastSource, UnityEngine.Vector3 pastTarget, UnityEngine.Vector3 target, System.Single deltaTime, System.Single speed)
		System.Single single = pastTarget.z
		pastSource.z = single
		return pastSource
		System.Single single2 = target.z
		System.Single single3 = pastTarget.z
		System.Single single4 = target.z
		System.Single single5 = target.z
		pastSource.z = single4
		return pastSource


