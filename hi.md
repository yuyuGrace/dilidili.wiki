hi/// <summary>
/// Log message event args.
/// </summary>
public class NotificationMessageEventArgs : EventArgs
{
	public NotificationInfo NotificationMessage { get; set; }

	public NotificationMessageEventArgs(NotificationInfo notificationMessage)
	{
		NotificationMessage = notificationMessage;
	}
}
public delegate void ProcessNotifictionEventHandler(object s, NotificationMessageEventArgs e);

public class NotificationHost
    {
		/// <summary>
		/// Memory queue for async notification.
		/// </summary>
		private Queue memoryQueue;
		/// <summary>
		/// Background thread send notification.
		/// </summary>
		private Thread notificationSender;
		/// <summary>
		/// Auto reset event handle
		/// </summary>
		private AutoResetEvent notificationSenderWaitHandle = new AutoResetEvent(false);
		//(namespace System.Threading
		//{
			// 摘要:
			//     通知正在等待的线程已发生事件。无法继承此类。
		//    [ComVisible(true)]
		//    public sealed class AutoResetEvent : EventWaitHandle
		//    {
				// 摘要:
				//     用一个指示是否将初始状态设置为终止的布尔值初始化 System.Threading.AutoResetEvent 类的新实例。
				//
				// 参数:
				//   initialState:
				//     若要将初始状态设置为终止，则为 true；若要将初始状态设置为非终止，则为 false。
		//        [SecuritySafeCritical]
		//        public AutoResetEvent(bool initialState);
		//    }
		//})
		/// <summary>
        /// Bulit-in setting for memory queue capacity 100
        /// </summary>
        internal const int defaultMemoryQueueCapacity = 100;
		public event ProcessNotifictionEventHandler OnReceiveNotification;
		NotificationSender sender = new NotificationSender();
		//(public class NotificationSender
		//    {
				/// <summary>
				/// Send notification to user
				/// </summary>
				/// <param name="notificationData"></param>
				/// <param name="notificaionType"></param>
				/// <returns></returns>
		//        public JsonResponse SendNotification(NotificationInfo notificationInfo)
		//        {
		//            FoundationAPI.Log("SDK.SendNotification", LoggingLevel.Informational, notificationInfo.ToString(), "jesstu@vipabc.com", "SendNotification");
		//           try
		//            {
		//               string url = string.Format("{0}/{1}", FoundationConfig.FoundationUrl, Constants.KEY_ACTION_SENDNOTIFICATION);

		//               ApiResult<JsonResponse> result = ApiHelper.Call<JsonResponse, object>(url, new { notificationInfo = notificationInfo }, ApiHttpMethod.POST);
		//                if (!result.IsServerError)
		//                {
		//                    return result.Result;
		//                }
		//                else
		//                {
		//                    FoundationAPI.Log("SDK.SendNotification", LoggingLevel.Error, result.ExceptionMessage, "jesstu@vipabc.com", "SendNotification");
		//                    return new JsonResponse(JsonResponse.STATUS_FAIL, result.StatusCode.ToString());
		//                }
		//            }
		//            catch (Exception ex)
		//            {
		//                FoundationAPI.Log("SDK.SendNotification", LoggingLevel.Error, ex.ToString(), "jesstu@vipabc.com", "SendNotification");
		//                LoginResult result = new LoginResult();
		//                result.Error = ex.Message;
		//                result.Status = LoginResult.STATUS_FAIL;
		//                return new JsonResponse(JsonResponse.STATUS_FAIL, "EXCEPTION");
		//            }
		//        }
		//	})

		/// <summary>
        ///  Default log handler.
        /// </summary>
        /// <param name="sender">Sender</param>
        /// <param name="e"></param>
        void NotificationSender(object sender, NotificationMessageEventArgs e)
        {
            notificationSenderWaitHandle.Set();
        }
		/// <summary>
        /// Thread worker for delivering notification message to server.
        /// </summary>
        private void ProcessNotificationMessage()
        {

            try
            {
                while (true)
                {
                    if (memoryQueue.Count > 0)
                    {
                        NotificationInfo msg = memoryQueue.Dequeue() as NotificationInfo;

                        if (msg.Extend == "Send")
                        {
                            sender.SendNotification(msg);
                        }
                        else
                        {
                            sender.CancelNotification(msg);
                        }
                    }
                    else
                    {
                        break;
                    }
                }

            }
            catch (Exception ex)
            {
                FoundationAPI.Log("Notification.ProcessNotificationMessage", LoggingLevel.Error, ex.ToString(), "jesstu@vipabc.com", "ProcessNotificationMessage");
            }
        }
		/// <summary>
        /// Thread worker.
        /// </summary>
        private void NotificationSenderThreadWorkder()
        {
            while (true)
            {
                notificationSenderWaitHandle.WaitOne();
                ProcessNotificationMessage();
            }
        }
		/// <summary>
		/// Singleton instance.
		/// </summary>
		public static readonly NotificationHost Instance = new NotificationHost();
		/// <summary>
		///construction function
		/// </summary>
		private NotificationHost()
        {
            memoryQueue = Queue.Synchronized(new Queue(defaultMemoryQueueCapacity));
            notificationSender = new Thread(new ThreadStart(NotificationSenderThreadWorkder));
            notificationSender.Start();
            OnReceiveNotification += NotificationSender;
        }
		/// <summary>
        /// Send notification to user by synchronous
        /// </summary>
        /// <param name="notificationData"></param>
        /// <param name="notificaionType"></param>
        /// <returns></returns>
		public void SendNotification(NotificationInfo notificationInfo)
        {
            notificationInfo.Extend = "Send";
            memoryQueue.Enqueue(notificationInfo);
            OnReceiveNotification(this, new NotificationMessageEventArgs(notificationInfo));
        }
		
	}