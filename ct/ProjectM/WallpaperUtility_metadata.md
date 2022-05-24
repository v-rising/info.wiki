Type: ProjectM.WallpaperUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetCurrentMeshVariationIndex:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x02725F10
		Ram Offset 0x182727110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: splitsPerStyle
			Type: ProjectM.ObjectSplits
			Default Value: 
		Parameter 3:
			Name: targetOrientation
			Type: ProjectM.WallpaperOrientation
			Default Value: 
	Method: GetOrientationForRotation:
		Accessibility: Public
		Return Type: ProjectM.WallpaperOrientation
		File Offset 0x02726080
		Ram Offset 0x182727280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: splitsPerStyle
			Type: ProjectM.ObjectSplits
			Default Value: 
	Method: GetOrientationIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02726200
		Ram Offset 0x182727400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: objectSplits
			Type: ProjectM.ObjectSplits
			Default Value: 
		Parameter 1:
			Name: orientation
			Type: ProjectM.WallpaperOrientation
			Default Value: 