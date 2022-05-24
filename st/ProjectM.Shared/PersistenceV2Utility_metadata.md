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
		File Offset 0x01D380B0
		Ram Offset 0x181d38cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetComponentsToRemoveFromArchetype:
		Accessibility: Public
		Return Type: Unity.Collections.NativeBitArray
		File Offset 0x01D37B10
		Ram Offset 0x181d38710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetComponentTypesThatExcludeArchetypes:
		Accessibility: Public
		Return Type: Unity.Collections.NativeBitArray
		File Offset 0x01D376E0
		Ram Offset 0x181d382e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: GetTypesToLogErrorFor:
		Accessibility: Public
		Return Type: Unity.Collections.NativeBitArray
		File Offset 0x01D38710
		Ram Offset 0x181d39310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: SetTypeFlag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01D39600
		Ram Offset 0x181d3a200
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
		File Offset 0x01D39860
		Ram Offset 0x181d3a460
		Virtual Method Slot: 65535

	Method: IsFromExcludedAssembly:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D38E70
		Ram Offset 0x181d39a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: IsCustomExcluded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D38DB0
		Ram Offset 0x181d399b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: SetCustomExcludeComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01D394A0
		Ram Offset 0x181d3a0a0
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
		File Offset 0x01D393E0
		Ram Offset 0x181d39fe0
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
		File Offset 0x01D38F50
		Ram Offset 0x181d39b50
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
		File Offset 0x01D390F0
		Ram Offset 0x181d39cf0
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
		File Offset 0x01D39270
		Ram Offset 0x181d39e70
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
		File Offset 0x01D391B0
		Ram Offset 0x181d39db0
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
		File Offset 0x01D39710
		Ram Offset 0x181d3a310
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
		File Offset 0x01D37570
		Ram Offset 0x181d38170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assemblyName
			Type: System.String
			Default Value: 