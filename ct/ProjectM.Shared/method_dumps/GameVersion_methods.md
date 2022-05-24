Type: GameVersion


	Generated Pseudocode:

	Declaring Type: GameVersion
	System.String ToString()
		System.Int32 minor = this.Minor
		System.Int32 revision = this.Revision

		System.String string = System.String.Format()
		return string



	Generated Pseudocode:

	Declaring Type: GameVersion
	System.Boolean Equals(GameVersion other)

		if (constant2 == constant1)

		    if (this.Minor == constant3)
		        System.Int32 revision = other.Revision
		        System.Boolean local3 = this.Revision == revision
		        return local3
		    endif
            
		    ulong local4 = 0
		    return local4


