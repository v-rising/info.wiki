Type: ProjectM.Hybrid.HybridMountComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Hybrid.IHybridComponent

	Field: AttachmentPoint
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LeftHandAttachmentPoint
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RightHandAttachmentPoint
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MountColliders
		Type: UnityEngine.CapsuleCollider[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RiderBendOffsetDuringIdle
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RiderBendOffsetDuringTrot
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: RiderBendOffsetDuringGallop
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: RiderLeanStrength
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: TrotVelocityThreshold
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: GallopVelocityThreshold
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA60C0
		Ram Offset 0x181fa72c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: hybridEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
