Type: OrthogonalRotationExtension


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.OrthogonalRotationExtension
	static ProjectM.Terrain.OrthogonalRotation InverseRotation(ProjectM.Terrain.OrthogonalRotation rotation)
		System.Int64 local1 = 360
		local1 -= rotation
		 += local1
		System.UInt64 local3 = (System.UInt64) local1 / 360
		local3 += local3
		System.Int64 local4 = local3 * 360
		local1 -= local4
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.OrthogonalRotationExtension
	static ProjectM.Terrain.OrthogonalRotation AddRotation(ProjectM.Terrain.OrthogonalRotation rotation, ProjectM.Terrain.OrthogonalRotation offset)
		il2cppMethodInfo += rotation
		 += il2cppMethodInfo
		System.UInt64 local3 = (System.UInt64) il2cppMethodInfo / 360
		local3 += local3
		System.Int64 local4 = local3 * 360
		il2cppMethodInfo -= local4
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.OrthogonalRotationExtension
	static ProjectM.Terrain.OrthogonalRotation SubtractRotation(ProjectM.Terrain.OrthogonalRotation rotation, ProjectM.Terrain.OrthogonalRotation offset)
		rotation -= offset
		 += rotation
		System.UInt64 local3 = (System.UInt64) rotation / 360
		local3 += local3
		System.Int64 local4 = local3 * 360
		rotation -= local4
		System.Int32 local5 = rotation.value__
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.OrthogonalRotationExtension
	static ProjectM.Tiles.TileRotation ToTileRotation(ProjectM.Terrain.OrthogonalRotation rotation)
		System.UInt64 local2 = local1 * 
		il2cppMethodInfo += 
		il2cppMethodInfo += il2cppMethodInfo
		System.Int64 local4 = il2cppMethodInfo * 360
		 -= local4
		System.UInt64 local5 = local3 * 
		il2cppMethodInfo += 
		il2cppMethodInfo += il2cppMethodInfo
		return il2cppMethodInfo


