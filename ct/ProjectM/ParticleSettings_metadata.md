Type: ProjectM.ParticleSettings:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.ParticleSettings/ParticleStopBehaviour
		ProjectM.ParticleSettings/VFXStopBehaviour
		ProjectM.ParticleSettings/ParticleSetting
		ProjectM.ParticleSettings/DecalSetting
		ProjectM.ParticleSettings/VisualEffectSetting

	Static Field: _ParticleSystemsInChildren
		Type: System.Collections.Generic.List`1<UnityEngine.ParticleSystem>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _DecalProjectorInChildren
		Type: System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _VisualEffectInChildren
		Type: System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ParticleSystems
		Type: ProjectM.ParticleSettings/ParticleSetting[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DecalProjectors
		Type: ProjectM.ParticleSettings/DecalSetting[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: VisualEffects
		Type: ProjectM.ParticleSettings/VisualEffectSetting[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Transform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UseCullingSphere
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: BoundingSphere
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: UseCullingDuration
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CullingDuration
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC8260
		Ram Offset 0x182ac9460
		Virtual Method Slot: 65535

	Method: EnsureChildrenExist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02AC8970
		Ram Offset 0x182ac9b70
		Virtual Method Slot: 65535

	Method: CreateParticleSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC8520
		Ram Offset 0x182ac9720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleSystems
			Type: System.Collections.Generic.List`1<UnityEngine.ParticleSystem>
			Default Value: 
	Method: CreateDecalSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC8290
		Ram Offset 0x182ac9490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: decalProjectors
			Type: System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector>
			Default Value: 
	Method: CreateVisualEffectSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC8760
		Ram Offset 0x182ac9960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: visualEffects
			Type: System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect>
			Default Value: 
	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC9080
		Ram Offset 0x182aca280
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC9250
		Ram Offset 0x182aca450
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02AC9130
		Ram Offset 0x182aca330
		Virtual Method Slot: 65535
