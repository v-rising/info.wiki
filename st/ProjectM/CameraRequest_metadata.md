Type: ProjectM.CameraRequest:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: RequestedCameraType
		Type: ProjectM.CameraType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RequestedOrbitCameraTargetEntity
		Type: System.Nullable`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RequestedOrbitCameraTargetLocation
		Type: System.Nullable`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x10
		Has Default: False
