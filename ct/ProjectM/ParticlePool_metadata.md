Type: ProjectM.Sequencer.ParticlePool:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: OutsideVision
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: UseParticlePooling
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: _Renderers
		Type: System.Collections.Generic.List`1<UnityEngine.Renderer>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Parent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _TrailRenderers
		Type: System.Collections.Generic.List`1<UnityEngine.TrailRenderer>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _PrefabToInstanceQueue
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.Queue`1<System.Int32>>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InstanceToPrefab
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InstanceIdToGameObject
		Type: System.Collections.Generic.Dictionary`2<System.Int32,UnityEngine.GameObject>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _HideOutsideVisionBlock
		Type: UnityEngine.MaterialPropertyBlock
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC80B0
		Ram Offset 0x182ac92b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: UnityEngine.Transform
			Default Value: 
	Method: HasInstanceReady:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02AC74A0
		Ram Offset 0x182ac86a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: UnityEngine.GameObject
			Default Value: 
	Method: GetInstance:
		Accessibility: Public
		Return Type: UnityEngine.GameObject
		File Offset 0x02AC6D20
		Ram Offset 0x182ac7f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: hideOutsideVision
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: playbackSpeed
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: instantiatedPrefab
			Type: System.Boolean
			Default Value: 
	Method: ReturnInstance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC7AA0
		Ram Offset 0x182ac8ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instance
			Type: UnityEngine.GameObject
			Default Value: 
	Method: WarmupPrefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC7EB0
		Ram Offset 0x182ac90b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: prefabAlreadyWarmedUp
			Type: System.Boolean
			Default Value: 
	Method: InstantiatePrefab:
		Accessibility: Private
		Return Type: UnityEngine.GameObject
		File Offset 0x02AC7540
		Ram Offset 0x182ac8740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: playbackSpeed
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: hideOutsideVision
			Type: System.Boolean
			Default Value: 
	Method: ValidateParticleSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC7C50
		Ram Offset 0x182ac8e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleSettings
			Type: ProjectM.ParticleSettings
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC6A80
		Ram Offset 0x182ac7c80
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC7FA0
		Ram Offset 0x182ac91a0
		Virtual Method Slot: 65535
