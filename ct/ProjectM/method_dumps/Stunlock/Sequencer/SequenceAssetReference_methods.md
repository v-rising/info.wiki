Type: SequenceAssetReference


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceAssetReference
	System.Void .ctor(Unity.Entities.Entity sequenceEntity, System.Int32 assetIndex)
		this.SequenceEntity = sequenceEntity
		this.AssetIndex = assetIndex
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceAssetReference
	System.Boolean Equals(Stunlock.Sequencer.SequenceAssetReference other)

		System.Boolean boolean = this.Equals()

		if (boolean == False)
		    return boolean
		endif
        
		System.Int32 assetIndex = other.AssetIndex
		System.Boolean local5 = this.AssetIndex == assetIndex
		return local5



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceAssetReference
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local4 = obj

		        System.Boolean boolean = this.Equals()

		        if (boolean != False)
		            System.Boolean local6 = this.AssetIndex == local4
		            return local6
		        endif
                
		        ulong local7 = 0
		        return local7



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceAssetReference
	System.Int32 GetHashCode()
		System.Int32 assetIndex = this.AssetIndex
		return assetIndex



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceAssetReference
	static System.Boolean TryGetAsset(Unity.Entities.EntityManager entityManager, Stunlock.Sequencer.SequenceAssetReference sequenceAssetReference)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()


