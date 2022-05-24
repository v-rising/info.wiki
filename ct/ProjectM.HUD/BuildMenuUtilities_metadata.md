Type: ProjectM.UI.BuildMenuUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.UI.BuildMenuUtilities/ObjectEditOptions

	Method: IsEditingPickedEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026FD2C0
		Ram Offset 0x1826fe4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: localCharacter
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: pickedEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetObjectEditOptions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026FD1A0
		Ram Offset 0x1826fe3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: hoverBlueprintTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: editOptions
			Type: ProjectM.UI.BuildMenuUtilities/ObjectEditOptions
			Default Value: 