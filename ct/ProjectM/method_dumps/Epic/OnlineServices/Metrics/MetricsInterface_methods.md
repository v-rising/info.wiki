Type: MetricsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.MetricsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.MetricsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.MetricsInterface
	Epic.OnlineServices.Result BeginPlayerSession(Epic.OnlineServices.Metrics.BeginPlayerSessionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsInternal, Epic.OnlineServices.Metrics.BeginPlayerSessionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Metrics_BeginPlayerSession(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.MetricsInterface
	Epic.OnlineServices.Result EndPlayerSession(Epic.OnlineServices.Metrics.EndPlayerSessionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Metrics.EndPlayerSessionOptionsInternal, Epic.OnlineServices.Metrics.EndPlayerSessionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Metrics_EndPlayerSession(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8


