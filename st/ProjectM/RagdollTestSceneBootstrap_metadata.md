Type: Unity.Physics.Extensions.RagdollTestSceneBootstrap:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: SubScene
		Type: Unity.Scenes.SubScene
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HybridModelPrefabs
		Type: UnityEngine.GameObject[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnKey
		Type: UnityEngine.KeyCode
		Offset in Defining Type: 0x28
		Has Default: False

	Field: NextKey
		Type: UnityEngine.KeyCode
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: PreviousKey
		Type: UnityEngine.KeyCode
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _World
		Type: Unity.Entities.World
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _BlobAssetStore
		Type: Unity.Entities.BlobAssetStore
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _HybridModelPrefabEntities
		Type: Unity.Entities.Entity[]
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SpawnIndex
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B027E0
		Ram Offset 0x184b033e0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B02BD0
		Ram Offset 0x184b037d0
		Virtual Method Slot: 65535

	Method: SetupInitialBoneTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B028B0
		Ram Offset 0x184b034b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ragdollDriverEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B027A0
		Ram Offset 0x184b033a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B02F40
		Ram Offset 0x184b03b40
		Virtual Method Slot: 65535
