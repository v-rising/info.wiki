Type: ProjectM.WallpaperUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetCurrentMeshVariationIndex:
		Accessibility: Public
		Return Type: System.Byte
		File Offset 0x04A6E260
		Ram Offset 0x184a6ee60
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
		File Offset 0x04A6E3D0
		Ram Offset 0x184a6efd0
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
		File Offset 0x04A6E550
		Ram Offset 0x184a6f150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: objectSplits
			Type: ProjectM.ObjectSplits
			Default Value: 
		Parameter 1:
			Name: orientation
			Type: ProjectM.WallpaperOrientation
			Default Value: 