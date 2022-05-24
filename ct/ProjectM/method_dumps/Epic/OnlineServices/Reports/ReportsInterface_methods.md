Type: ReportsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.ReportsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.ReportsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.ReportsInterface
	System.Void SendPlayerBehaviorReport(Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptions options, System.Object clientData, Epic.OnlineServices.Reports.OnSendPlayerBehaviorReportCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal, Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptions>()
		Epic.OnlineServices.Reports.OnSendPlayerBehaviorReportCompleteCallbackInternal onSendPlayerBehaviorReportCompleteCallbackInternal = new Epic.OnlineServices.Reports.OnSendPlayerBehaviorReportCompleteCallbackInternal()
		ulong local8 = 0

		onSendPlayerBehaviorReportCompleteCallbackInternal..ctor(local8, {'OnSendPlayerBehaviorReportCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate[] delegateArray = System.Array.Empty<System.Delegate>()

		Epic.OnlineServices.Helper.AddCallback(local4, clientData, completionDelegate, onSendPlayerBehaviorReportCompleteCallbackInternal, delegateArray) //(IntPtr& clientDataAddress, Object clientData, Delegate publicDelegate, Delegate privateDelegate, Delegate[] structDelegates)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Reports_SendPlayerBehaviorReport(InnerHandle, local4, local4, onSendPlayerBehaviorReportCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSendPlayerBehaviorReportCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.ReportsInterface
	static System.Void OnSendPlayerBehaviorReportCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Reports.OnSendPlayerBehaviorReportCompleteCallback, Epic.OnlineServices.Reports.SendPlayerBehaviorReportCompleteCallbackInfoInternal, Epic.OnlineServices.Reports.SendPlayerBehaviorReportCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


