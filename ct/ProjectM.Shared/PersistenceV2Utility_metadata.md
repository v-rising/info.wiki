Type: ProjectM.Shared.PersistenceV2Utility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Shared.PersistenceV2Utility/CustomTypeData

	Static Field: _CustomHandledTypeData
		Type: System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _ExcludedAssemblies
		Type: System.Collections.Generic.HashSet`1<System.String>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _CustomExcludedManagedTypes
		Type: System.Collections.Generic.HashSet`1<System.String>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: GetExcludedComponentTypes:
		Accessibility: Public
		Return Type: Unity.Collections.NativeBitArray
		File Offset 0x038730C0
		Ram Offset 0x1838742c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetComponentsToRemoveFromArchetype:
		Accessibility: Public
		Return Type: Unity.Collections.NativeBitArray
		File Offset 0x03872B20
		Ram Offset 0x183873d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetComponentTypesThatExcludeArchetypes:
		Accessibility: Public
		Return Type: Unity.Collections.NativeBitArray
		File Offset 0x038726F0
		Ram Offset 0x1838738f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetTypesToLogErrorFor:
		Accessibility: Public
		Return Type: Unity.Collections.NativeBitArray
		File Offset 0x03873720
		Ram Offset 0x183874920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: SetTypeFlag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03874610
		Ram Offset 0x183875810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: excludedTypes
			Type: Unity.Collections.NativeBitArray
			Default Value: 
		Parameter 2:
			Name: exclude
			Type: System.Boolean
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03874870
		Ram Offset 0x183875a70
		Virtual Method Slot: 65535

	Method: IsFromExcludedAssembly:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03873E80
		Ram Offset 0x183875080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: IsCustomExcluded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03873DC0
		Ram Offset 0x183874fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: SetCustomExcludeComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038744B0
		Ram Offset 0x1838756b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: excludeComponent
			Type: ProjectM.ExcludePersistenceOptions
			Default Value: 
	Method: SetCustomExcludeComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038743F0
		Ram Offset 0x1838755f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: excludeComponent
			Type: ProjectM.ExcludePersistenceOptions
			Default Value: 
	Method: SetCustomComponentExcludesArchetype:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03873F60
		Ram Offset 0x183875160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: excludeArchetype
			Type: System.Boolean
			Default Value: True
	Method: SetCustomComponentExcludesArchetype:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03874100
		Ram Offset 0x183875300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: excludeArchetype
			Type: System.Boolean
			Default Value: True
	Method: SetCustomExcludeAndLogErrorIfTypeSaved:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03874280
		Ram Offset 0x183875480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: logError
			Type: System.Boolean
			Default Value: 
	Method: SetCustomExcludeAndLogErrorIfTypeSaved:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038741C0
		Ram Offset 0x1838753c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: logError
			Type: System.Boolean
			Default Value: 
	Method: TryGetType:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03874720
		Ram Offset 0x183875920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: errorHeader
			Type: System.String
			Default Value: PersistenceV2Utility
		Parameter 3:
			Name: logError
			Type: System.Boolean
			Default Value: True
	Method: ExcludeAssembly:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03872580
		Ram Offset 0x183873780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assemblyName
			Type: System.String
			Default Value: 