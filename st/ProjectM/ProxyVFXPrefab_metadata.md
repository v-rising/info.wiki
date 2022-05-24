Type: ProjectM.Presentation.ProxyVFXPrefab:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Static Field: DescriptionString
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 
            * VFX Parameters of Type:
                -float
                -float2
                -float3
                -float4
                -int
                -bool
                -gradient
                -texture
                -curve
            

	Field: ParticleSystemsBlobAssetRef
		Type: Unity.Entities.BlobAssetReference`1<ProjectM.Presentation.ProxyVFXParticleSystemListBlobAsset>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Textures
		Type: System.Collections.Generic.List`1<UnityEngine.Texture>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Curves
		Type: System.Collections.Generic.List`1<UnityEngine.AnimationCurve>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Gradients
		Type: System.Collections.Generic.List`1<ProjectM.Presentation.ProxyVFXGradient>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Names
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: System.ICloneable.Clone:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 4

	Method: CopyFrom:
		Accessibility: Public
		Return Type: ProjectM.Presentation.ProxyVFXPrefab
		File Offset 0x04831690
		Ram Offset 0x184832290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: visualEffects
			Type: UnityEngine.VFX.VisualEffect[]
			Default Value: 
	Method: CopyTo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04832300
		Ram Offset 0x184832f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: visualEffects
			Type: UnityEngine.VFX.VisualEffect[]
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Presentation.ProxyVFXPrefab
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04832D60
		Ram Offset 0x184833960
		Virtual Method Slot: 65535
