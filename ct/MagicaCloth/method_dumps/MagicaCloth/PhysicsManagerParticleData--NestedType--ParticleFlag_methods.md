Type: ParticleFlag


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Void .ctor(System.UInt32[] flags)
		ulong local2 = 0
		this.flag = local2
		System.Int32 length = flags.Length

		if (local2 < length)
		    System.UInt32 uInt32 = flags[local2]
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsFlag(System.UInt32 flag)
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Void SetFlag(System.UInt32 flag, System.Boolean sw)

		if (sw == False)
		    this.flag = flag
		    return
		endif
        
		this.flag = constant1
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsValid()
		return constant1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Void SetEnable(System.Boolean sw)
		this.flag = constant1
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsFixed()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsKinematic()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsHold()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsCollider()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsReadTransform()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsWriteTransform()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsRestoreTransform()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsUnityPhysics()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsReadSclTransform()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerParticleData/ParticleFlag
	System.Boolean IsParentTransform()
		return 


