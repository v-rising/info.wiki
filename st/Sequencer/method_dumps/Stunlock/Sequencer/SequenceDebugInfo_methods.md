Type: SequenceDebugInfo


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.SequenceDebugInfo
	System.String ToString()
		System.Int32 sequenceAssetGuid = this.SequenceAssetGuid
		System.Int32 creatorGuid = this.CreatorGuid

		System.String string = System.String.Format("SequenceDebugInfo(SequenceAssetGuid: {0}, CreatorGuid: {1})", sequenceAssetGuid, sequenceAssetGuid) //(String format, Object arg0, Object arg1)
		return string


