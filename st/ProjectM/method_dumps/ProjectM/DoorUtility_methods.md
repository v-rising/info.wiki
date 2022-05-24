Type: DoorUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.DoorUtility
	static System.Boolean ShouldOpenLeft(Unity.Mathematics.float3 interactFromPosition, Unity.Mathematics.float3 doorPosition, ProjectM.Tiles.TileRotation doorRotation)
		System.Single single = interactFromPosition.z
		System.Single single2 = doorPosition.z

		Unity.Mathematics.float2 normalFromRotation = ProjectM.Tiles.TileUtility.GetNormalFromRotation(doorRotation) //(TileRotation tileRotation)
		ulong local7 = 0
		  =  * .
		  = single2 * .
		return normalFromRotation


