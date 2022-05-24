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
		File Offset 0x04B68A20
		Ram Offset 0x184b69620
		Virtual Method Slot: 65535

	Method: EnsureChildrenExist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B69130
		Ram Offset 0x184b69d30
		Virtual Method Slot: 65535

	Method: CreateParticleSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B68CE0
		Ram Offset 0x184b698e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particleSystems
			Type: System.Collections.Generic.List`1<UnityEngine.ParticleSystem>
			Default Value: 
	Method: CreateDecalSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B68A50
		Ram Offset 0x184b69650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: decalProjectors
			Type: System.Collections.Generic.List`1<UnityEngine.Rendering.HighDefinition.DecalProjector>
			Default Value: 
	Method: CreateVisualEffectSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B68F20
		Ram Offset 0x184b69b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: visualEffects
			Type: System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect>
			Default Value: 
	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B69840
		Ram Offset 0x184b6a440
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B69A10
		Ram Offset 0x184b6a610
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B698F0
		Ram Offset 0x184b6a4f0
		Virtual Method Slot: 65535
