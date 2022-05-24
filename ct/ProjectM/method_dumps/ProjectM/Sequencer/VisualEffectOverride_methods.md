Type: VisualEffectOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VisualEffectOverride
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]

		System.Int32 hashCode = .GetHashCode()
		System.String effectName = this.EffectName

		System.Int32 hashCode2 = effectName.GetHashCode()
		System.String name = this.Name

		System.Int32 hashCode3 = name.GetHashCode()

		System.Int32 hashCode4 = .GetHashCode()
		hashCode4 += 2183534289
		System.Int64 local10 = hashCode3 * 0x5AAAAAD7
		System.Int64 local11 = hashCode * 0x325D7C39
		local11 -= local10
		System.Int64 local12 =  * 0x1724D221
		local11 += local12
		System.Int64 local13 = hashCode2 * 0x7C71BF6F
		local11 -= local13
		hashCode4 += local11
		return hashCode4
		throw new System.NullReferenceException()


