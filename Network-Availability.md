Checking network connectivity with the `ReachabilitySwift` pod.

The following class is an easy way to check and subscribe to network connection changes.

    import Foundation
    import Reachability

    class NetworkManager: NSObject {
        static let shared = NetworkManager()
        var reachability: Reachability!

        override init() {
            super.init()

            reachability = Reachability()

            NotificationCenter.default.addObserver(self, selector: #selector(networkStatusChanged(_:)), name: .reachabilityChanged, object: reachability)

            do {
                // Start the network status notifier
                try reachability.startNotifier()
            } catch {
                print("Unable to start notifier")
            }
        }

        @objc func networkStatusChanged(_ notification: Notification) {
            // Do something globally here!
        }

        static func stopNotifier() -> Void {
            do {
                // Stop the network status notifier
                try (NetworkManager.shared.reachability).startNotifier()
            } catch {
                print("Error stopping notifier")
            }
        }

        // Network is reachable
        static func isReachable(completed: @escaping (NetworkManager) -> Void) {
            if (NetworkManager.shared.reachability).connection != .none {
                completed(NetworkManager.shared)
            }
        }

        // Network is unreachable
        static func isUnreachable(completed: @escaping (NetworkManager) -> Void) {
            if (NetworkManager.shared.reachability).connection == .none {
                completed(NetworkManager.shared)
            }
        }

        // Network is reachable via WWAN/Cellular
        static func isReachableViaWWAN(completed: @escaping (NetworkManager) -> Void) {
            if (NetworkManager.shared.reachability).connection == .cellular {
                completed(NetworkManager.shared)
            }
        }

        // Network is reachable via WiFi
        static func isReachableViaWiFi(completed: @escaping (NetworkManager) -> Void) {
            if (NetworkManager.shared.reachability).connection == .wifi {
                completed(NetworkManager.shared)
            }
        }
    }



To make a connection check: 

    NetworkManager.isUnreachable() { _ in
        print("no internet")
    }

To start a subscription:

    NetworkManager.shared.reachability.whenReachable = { reacchability in
        print("yes internet")
    }

[Credit to Neo Ighodaro](https://dev.to/neo/handling-internet-connection-reachability-in-swift-32j9)