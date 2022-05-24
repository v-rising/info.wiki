Type: ProjectM.Presentation.Trails.StunParticleSystem:
	Base Class: 
		System.Object

	Interfaces:

	Field: _Particles
		Type: ProjectM.Presentation.Trails.Particle[]
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Color
		Type: UnityEngine.Color32[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PositionData
		Type: ProjectM.Presentation.Trails.ParticlePositionData[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _MinIndex
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _MaxIndex
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _MaxParticles
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Method: get_ParticlesAlive:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04BB4AB0
		Ram Offset 0x184bb56b0
		Virtual Method Slot: 65535

	Method: get_MaxParticleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00830E00
		Ram Offset 0x180831a00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BB49F0
		Ram Offset 0x184bb55f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxParticleCount
			Type: System.Int32
			Default Value: 
	Method: ClearParticleSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BB40B0
		Ram Offset 0x184bb4cb0
		Virtual Method Slot: 65535

	Method: EmitParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BB4230
		Ram Offset 0x184bb4e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particle
			Type: ProjectM.Presentation.Trails.ParticleCreationData
			Default Value: 
	Method: EmitParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BB40C0
		Ram Offset 0x184bb4cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: particle
			Type: ProjectM.Presentation.Trails.ParticleCreationData
			Default Value: 
		Parameter 1:
			Name: localOffset
			Type: UnityEngine.Vector3
			Default Value: 
	Method: GetParticleArrayData:
		Accessibility: Public
		Return Type: ProjectM.Presentation.Trails.ParticleArrayData
		File Offset 0x04BB4380
		Ram Offset 0x184bb4f80
		Virtual Method Slot: 65535

	Method: UpdateParticleSystem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BB4440
		Ram Offset 0x184bb5040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: emitterData
			Type: ProjectM.Presentation.Trails.EmitterData
			Default Value: 