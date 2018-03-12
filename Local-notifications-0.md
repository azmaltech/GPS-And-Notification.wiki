http://www.thomashanning.com/push-notifications-local-notifications-tutorial/

     import UserNotifications

        @available(iOS 10.0, *)
     @UIApplicationMain
     class AppDelegate: UIResponder, UIApplicationDelegate, GIDSignInDelegate, UNUserNotificationCenterDelegate{
    
    var window: UIWindow?
    
    func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
       completionHandler([.alert, .sound])
    }
    
    func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse, withCompletionHandler completionHandler: @escaping () -> Void) {
    
        if response.notification.request.identifier == "testIdentifier" {
            print("handling notification with the identifier")
        }
        completionHandler()
    }
    
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
     
       // UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .badge, .sound]) { (granted, error) in
         //   print("granted: (\(granted)")
       // }
    
        
        // notification
        UNUserNotificationCenter.current().delegate = self
        UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .badge, .sound]) { (granted, error) in
            
            print("granted: \(granted)")
            print("error: \(String(describing: error))")
        }

    
        return true
        }
    

      class HomeViewCon: UIViewController {

      override func viewDidLoad() {
        super.viewDidLoad()
        
        
        // notification
        let content = UNMutableNotificationContent()
        content.title = "70 Doors"
        content.body = "custom message"
        content.sound = UNNotificationSound.default()
        
        let trigger = UNTimeIntervalNotificationTrigger(timeInterval: 10, repeats: false)
        
        let request = UNNotificationRequest(identifier: "testIdentifier", content: content, trigger: trigger)
        
        UNUserNotificationCenter.current().add(request, withCompletionHandler: nil)
      }
       }