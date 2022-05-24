Type: MetricTags


	Generated Pseudocode:

	Declaring Type: StunMetrics.MetricTags
	System.Void .ctor(System.String[] tags)

		System.String[] stringArray = System.Linq.Enumerable.ToArray<System.String>(tags) //(IEnumerable`1 source)
		this.tags = stringArray



	Generated Pseudocode:

	Declaring Type: StunMetrics.MetricTags
	System.Void .ctor(System.Collections.Generic.IEnumerable`1<System.String> tags)

		System.String[] stringArray = System.Linq.Enumerable.ToArray<System.String>(tags) //(IEnumerable`1 source)

		System.String[] stringArray2 = System.Linq.Enumerable.ToArray<System.String>(stringArray) //(IEnumerable`1 source)
		this.tags = stringArray2



	Generated Pseudocode:

	Declaring Type: StunMetrics.MetricTags
	static System.Void .cctor()
		ulong local0 = 0
		System.String[] local1 = new System.String[local0]
		StunMetrics.MetricTags.empty = local1

		System.String[] stringArray = System.Linq.Enumerable.ToArray<System.String>()

		System.String[] stringArray2 = System.Linq.Enumerable.ToArray<System.String>(stringArray) //(IEnumerable`1 source)
		 += 8
		StunMetrics.MetricTags.empty = stringArray2
		return


