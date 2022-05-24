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
		File Offset 0x008488A0
		Ram Offset 0x1808494a0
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
		File Offset 0x04BF71C0
		Ram Offset 0x184bf7dc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: Stunlock.Sequencer.SequenceAssetReference
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BF7210
		Ram Offset 0x184bf7e10
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04BF72C0
		Ram Offset 0x184bf7ec0
		Virtual Method Slot: 2

	Method: TryGetAsset:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0055E500
		Ram Offset 0x18055f100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: sequenceAssetReference
			Type: Stunlock.Sequencer.SequenceAssetReference
			Default Value: 