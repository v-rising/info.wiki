Type: ProjectM.FreeCameraState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.FreeCameraState/LerpVariables

	Field: StaticCamera
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LastTarget
		Type: ProjectM.FreeCameraState/LerpVariables
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Target
		Type: ProjectM.FreeCameraState/LerpVariables
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Current
		Type: ProjectM.FreeCameraState/LerpVariables
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MovementSpeed
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False
