Type: Stunlock.Sequencer.SequenceAssetReference:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<Stunlock.Sequencer.SequenceAssetReference>

	Field: SequenceEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AssetIndex
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BCA9C0
		Ram Offset 0x181bcbbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: assetIndex
			Type: System.Int32
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02E5E330
		Ram Offset 0x182e5f530
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: Stunlock.Sequencer.SequenceAssetReference
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02E5E380
		Ram Offset 0x182e5f580
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02E5E430
		Ram Offset 0x182e5f630
		Virtual Method Slot: 2

	Method: TryGetAsset:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019405D0
		Ram Offset 0x1819417d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: sequenceAssetReference
			Type: Stunlock.Sequencer.SequenceAssetReference
			Default Value: 