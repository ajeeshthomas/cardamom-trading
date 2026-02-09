import 'dart:async';
import 'dart:math';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

// --- MAIN ENTRY POINT ---
void main() {
  runApp(const ElamBazarApp());
}

class ElamBazarApp extends StatelessWidget {
  const ElamBazarApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Elam Bazar',
      theme: ThemeData(
        // BRANDING: Cardamom Green & Gold
        primaryColor: const Color(0xFF006400),
        scaffoldBackgroundColor: const Color(0xFFF5F7FA), // Light grey-blue background
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF006400),
          secondary: const Color(0xFFFFD700), // Gold accent
          surface: Colors.white,
        ),
        appBarTheme: const AppBarTheme(
          backgroundColor: Color(0xFF006400),
          foregroundColor: Colors.white,
          elevation: 0,
          centerTitle: true,
        ),
        elevatedButtonTheme: ElevatedButtonThemeData(
          style: ElevatedButton.styleFrom(
            backgroundColor: const Color(0xFF006400),
            foregroundColor: Colors.white,
            elevation: 0,
            shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
          ),
        ),
      ),
      home: const LoginScreen(),
    );
  }
}

// --- DATA MODELS ---
class Batch {
  final String id;
  final String seller;
  final String aggregationCenter; // Replaces "Pooling"
  final String grade;
  final double literWeight;
  final double moisture;
  final double startPrice;

  Batch({
    required this.id,
    required this.seller,
    required this.aggregationCenter,
    required this.grade,
    required this.literWeight,
    required this.moisture,
    required this.startPrice,
  });
}

// MOCK DATA
final List<Batch> mockBatches = [
  Batch(id: "B-2026-01", seller: "Vandanmedu Planters", aggregationCenter: "Kattappana", grade: "8mm Bold", literWeight: 435, moisture: 10.2, startPrice: 1480),
  Batch(id: "B-2026-02", seller: "High Range Spices", aggregationCenter: "Puttady", grade: "7-8mm", literWeight: 415, moisture: 11.0, startPrice: 1350),
  Batch(id: "B-2026-03", seller: "Green Valley", aggregationCenter: "Bodimettu", grade: "Bulk / Graded", literWeight: 390, moisture: 9.8, startPrice: 1220),
];

// --- SCREEN 1: LOGIN ---
class LoginScreen extends StatefulWidget {
  const LoginScreen({super.key});

  @override
  State<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  bool _isLoading = false;

  void _login() async {
    setState(() => _isLoading = true);
    await Future.delayed(const Duration(seconds: 1)); // Simulating API
    if (mounted) {
      Navigator.pushReplacement(context, MaterialPageRoute(builder: (_) => const DashboardScreen()));
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(24.0),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              const Icon(Icons.eco, size: 80, color: Color(0xFF006400)),
              const SizedBox(height: 16),
              const Text("Elam Bazar", textAlign: TextAlign.center, style: TextStyle(fontSize: 32, fontWeight: FontWeight.bold, color: Color(0xFF006400))),
              const Text("Unified Trading Platform", textAlign: TextAlign.center, style: TextStyle(fontSize: 16, color: Colors.grey)),
              const SizedBox(height: 48),
              const TextField(
                keyboardType: TextInputType.phone,
                decoration: InputDecoration(
                  labelText: "Mobile Number",
                  prefixText: "+91 ",
                  border: OutlineInputBorder(),
                  prefixIcon: Icon(Icons.phone),
                ),
              ),
              const SizedBox(height: 24),
              SizedBox(
                height: 50,
                child: ElevatedButton(
                  onPressed: _isLoading ? null : _login,
                  child: _isLoading ? const CircularProgressIndicator(color: Colors.white) : const Text("GET OTP", style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// --- SCREEN 2: DASHBOARD ---
class DashboardScreen extends StatelessWidget {
  const DashboardScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text("Market Overview"),
        leading: const Icon(Icons.menu),
        actions: [const Icon(Icons.notifications), const SizedBox(width: 16)],
      ),
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // TICKER
            Container(
              width: double.infinity,
              color: Colors.black87,
              padding: const EdgeInsets.symmetric(vertical: 10, horizontal: 16),
              child: const Text(
                "MARKET AVG: ₹1,520/kg ▲ (+1.2%)   •   ARRIVALS: 45,000kg",
                style: TextStyle(color: Colors.greenAccent, fontFamily: 'Courier', fontWeight: FontWeight.bold),
              ),
            ),
            
            Padding(
              padding: const EdgeInsets.all(16.0),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  const Text("Welcome Back,", style: TextStyle(fontSize: 16, color: Colors.grey)),
                  const Text("Spice Shuttle", style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold)),
                  const SizedBox(height: 20),
                  
                  // LIVE TRADING CARD
                  InkWell(
                    onTap: () => Navigator.push(context, MaterialPageRoute(builder: (_) => const TradeListScreen())),
                    child: Container(
                      width: double.infinity,
                      padding: const EdgeInsets.all(20),
                      decoration: BoxDecoration(
                        gradient: const LinearGradient(colors: [Color(0xFF006400), Color(0xFF004d00)]),
                        borderRadius: BorderRadius.circular(16),
                        boxShadow: [BoxShadow(color: Colors.green.withOpacity(0.3), blurRadius: 10, offset: const Offset(0, 5))],
                      ),
                      child: Column(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: [
                          Row(
                            mainAxisAlignment: MainAxisAlignment.spaceBetween,
                            children: [
                              const Text("LIVE TRADING NOW", style: TextStyle(color: Colors.white70, fontWeight: FontWeight.bold, letterSpacing: 1)),
                              Container(
                                padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
                                decoration: BoxDecoration(color: Colors.red, borderRadius: BorderRadius.circular(4)),
                                child: const Text("LIVE", style: TextStyle(color: Colors.white, fontSize: 10, fontWeight: FontWeight.bold)),
                              )
                            ],
                          ),
                          const SizedBox(height: 12),
                          const Text("Batch #B-2026-01", style: TextStyle(color: Colors.white, fontSize: 26, fontWeight: FontWeight.bold)),
                          const Text("Vandanmedu Aggregation Center", style: TextStyle(color: Colors.white70)),
                          const SizedBox(height: 20),
                          const Row(
                            children: [
                              Text("Join Room", style: TextStyle(color: Colors.amber, fontWeight: FontWeight.bold)),
                              Icon(Icons.arrow_forward, color: Colors.amber, size: 16)
                            ],
                          )
                        ],
                      ),
                    ),
                  ),
                  
                  const SizedBox(height: 30),
                  const Text("Quick Stats", style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
                  const SizedBox(height: 12),
                  Row(
                    children: [
                      _statCard("Avg Price", "₹1,520", Icons.trending_up, Colors.blue),
                      const SizedBox(width: 12),
                      _statCard("Won Batches", "12", Icons.inventory, Colors.orange),
                    ],
                  )
                ],
              ),
            ),
          ],
        ),
      ),
      bottomNavigationBar: BottomNavigationBar(
        selectedItemColor: const Color(0xFF006400),
        unselectedItemColor: Colors.grey,
        currentIndex: 0,
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.dashboard), label: "Market"),
          BottomNavigationBarItem(icon: Icon(Icons.gavel), label: "Trades"),
          BottomNavigationBarItem(icon: Icon(Icons.receipt_long), label: "Ledger"),
        ],
      ),
    );
  }

  Widget _statCard(String label, String val, IconData icon, Color color) {
    return Expanded(
      child: Container(
        padding: const EdgeInsets.all(16),
        decoration: BoxDecoration(
          color: Colors.white,
          borderRadius: BorderRadius.circular(12),
          border: Border.all(color: Colors.grey[200]!),
        ),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Icon(icon, color: color),
            const SizedBox(height: 8),
            Text(val, style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
            Text(label, style: const TextStyle(color: Colors.grey)),
          ],
        ),
      ),
    );
  }
}

// --- SCREEN 3: TRADE LIST ---
class TradeListScreen extends StatelessWidget {
  const TradeListScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("Trading Floor")),
      body: ListView.builder(
        padding: const EdgeInsets.all(16),
        itemCount: mockBatches.length,
        itemBuilder: (context, index) {
          final batch = mockBatches[index];
          return Card(
            elevation: 2,
            margin: const EdgeInsets.only(bottom: 16),
            shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
            child: InkWell(
              onTap: () => Navigator.push(context, MaterialPageRoute(builder: (_) => LiveTradingRoom(batch: batch))),
              child: Padding(
                padding: const EdgeInsets.all(16.0),
                child: Row(
                  children: [
                    Container(
                      width: 60, height: 60,
                      decoration: BoxDecoration(color: Colors.grey[200], borderRadius: BorderRadius.circular(8)),
                      child: const Icon(Icons.image, color: Colors.grey),
                    ),
                    const SizedBox(width: 16),
                    Expanded(
                      child: Column(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: [
                          Text(batch.id, style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
                          Text("${batch.aggregationCenter} Center", style: const TextStyle(fontSize: 12, color: Colors.grey)),
                          const SizedBox(height: 4),
                          Text("Grade: ${batch.grade}", style: const TextStyle(fontSize: 12, fontWeight: FontWeight.bold)),
                        ],
                      ),
                    ),
                    Column(
                      children: [
                        Text("₹${batch.startPrice}", style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 18, color: Color(0xFF006400))),
                        const SizedBox(height: 8),
                        Container(
                          padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
                          decoration: BoxDecoration(color: const Color(0xFF006400), borderRadius: BorderRadius.circular(20)),
                          child: const Text("TRADE", style: TextStyle(color: Colors.white, fontSize: 10, fontWeight: FontWeight.bold)),
                        )
                      ],
                    )
                  ],
                ),
              ),
            ),
          );
        },
      ),
    );
  }
}

// --- SCREEN 4: LIVE TRADING ROOM (CORE) ---
class LiveTradingRoom extends StatefulWidget {
  final Batch batch;
  const LiveTradingRoom({super.key, required this.batch});

  @override
  State<LiveTradingRoom> createState() => _LiveTradingRoomState();
}

class _LiveTradingRoomState extends State<LiveTradingRoom> {
  // State
  late double currentPrice;
  int timeLeft = 20; // Seconds
  List<String> offerLog = ["Trading Started"];
  Timer? _timer;
  Timer? _botTimer;

  @override
  void initState() {
    super.initState();
    currentPrice = widget.batch.startPrice;
    _startTimer();
    _startBots();
  }

  void _startTimer() {
    _timer = Timer.periodic(const Duration(seconds: 1), (t) {
      if (timeLeft > 0) {
        setState(() => timeLeft--);
      } else {
        _timer?.cancel();
        _botTimer?.cancel();
        _showEndDialog();
      }
    });
  }

  // Simulates other traders placing offers
  void _startBots() {
    _botTimer = Timer.periodic(const Duration(seconds: 3), (t) {
      if (timeLeft > 5 && Random().nextBool()) {
        int increment = [2, 5, 10][Random().nextInt(3)];
        setState(() {
          currentPrice += increment;
          timeLeft = 15; // Soft Close: Reset timer
          offerLog.insert(0, "Trader #${Random().nextInt(800) + 100} offered +₹$increment");
        });
      }
    });
  }

  void _placeOffer(int amount) {
    setState(() {
      currentPrice += amount;
      timeLeft = 15; // Reset timer for you too
      offerLog.insert(0, "YOU offered +₹$amount");
    });
    HapticFeedback.lightImpact(); // Vibration
  }

  void _showEndDialog() {
    showDialog(
      context: context,
      barrierDismissible: false,
      builder: (_) => AlertDialog(
        title: const Text("Trading Closed"),
        content: Text("Batch sold for ₹$currentPrice"),
        actions: [
          TextButton(
            onPressed: () {
              Navigator.pop(context);
              Navigator.pop(context);
            },
            child: const Text("Exit Room"),
          )
        ],
      ),
    );
  }

  @override
  void dispose() {
    _timer?.cancel();
    _botTimer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.batch.id),
        actions: [
          // Timer Badge
          Container(
            margin: const EdgeInsets.only(right: 16),
            padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
            decoration: BoxDecoration(
              color: timeLeft < 10 ? Colors.red : Colors.green[800],
              borderRadius: BorderRadius.circular(16),
            ),
            child: Row(
              children: [
                const Icon(Icons.timer, size: 14, color: Colors.white),
                const SizedBox(width: 4),
                Text("$timeLeft s", style: const TextStyle(fontWeight: FontWeight.bold, color: Colors.white)),
              ],
            ),
          )
        ],
      ),
      body: Column(
        children: [
          // 1. PRODUCT VISUALS & METRICS
          Expanded(
            flex: 4,
            child: Container(
              color: Colors.white,
              child: Column(
                children: [
                  // Image / Video Placeholder
                  Expanded(
                    child: Container(
                      color: Colors.grey[100],
                      width: double.infinity,
                      child: const Center(child: Icon(Icons.videocam_off, size: 50, color: Colors.grey)),
                    ),
                  ),
                  // Grading Strip
                  Container(
                    padding: const EdgeInsets.symmetric(vertical: 12),
                    decoration: BoxDecoration(border: Border(top: BorderSide(color: Colors.grey[200]!))),
                    child: Row(
                      mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                      children: [
                        _metric("LITER WT", "${widget.batch.literWeight} g"),
                        _verticalDivider(),
                        _metric("MOISTURE", "${widget.batch.moisture}%"),
                        _verticalDivider(),
                        _metric("SIZE", widget.batch.grade),
                      ],
                    ),
                  ),
                  // View Full Details Link
                  TextButton.icon(
                    onPressed: () => Navigator.push(context, MaterialPageRoute(builder: (_) => BatchDetailsScreen(batch: widget.batch))),
                    icon: const Icon(Icons.analytics_outlined, size: 16),
                    label: const Text("View Full Lab Report"),
                  ),
                ],
              ),
            ),
          ),

          // 2. OFFER INTERFACE
          Expanded(
            flex: 5,
            child: Container(
              padding: const EdgeInsets.all(20),
              decoration: const BoxDecoration(
                color: Colors.white,
                borderRadius: BorderRadius.vertical(top: Radius.circular(24)),
                boxShadow: [BoxShadow(color: Colors.black12, blurRadius: 10, offset: Offset(0, -4))],
              ),
              child: Column(
                children: [
                  const Text("Current Best Offer", style: TextStyle(color: Colors.grey, fontSize: 12)),
                  Text(
                    "₹${currentPrice.toStringAsFixed(0)}",
                    style: const TextStyle(fontSize: 56, fontWeight: FontWeight.w900, color: Color(0xFF006400), height: 1.0),
                  ),
                  
                  const Divider(height: 30),
                  
                  // Offer Log
                  Expanded(
                    child: ListView.builder(
                      itemCount: offerLog.length,
                      itemBuilder: (context, index) {
                        final log = offerLog[index];
                        final isMe = log.contains("YOU");
                        return Padding(
                          padding: const EdgeInsets.symmetric(vertical: 2),
                          child: Text(
                            log,
                            textAlign: TextAlign.center,
                            style: TextStyle(
                              fontSize: 12,
                              color: isMe ? Colors.green[700] : Colors.grey[600],
                              fontWeight: isMe ? FontWeight.bold : FontWeight.normal,
                            ),
                          ),
                        );
                      },
                    ),
                  ),

                  const SizedBox(height: 10),
                  
                  // --- THE 3 BUTTONS (Recommended Layout) ---
                  Row(
                    children: [
                      // +2 Button
                      Expanded(
                        child: _offerButton(2, Colors.grey[100]!, Colors.black87),
                      ),
                      const SizedBox(width: 12),
                      
                      // +5 Button
                      Expanded(
                        child: _offerButton(5, const Color(0xFFE8F5E9), const Color(0xFF006400)), // Light Green
                      ),
                      const SizedBox(width: 12),
                      
                      // +10 Button
                      Expanded(
                        child: _offerButton(10, const Color(0xFF006400), Colors.white), // Dark Green
                      ),
                    ],
                  ),
                ],
              ),
            ),
          ),
        ],
      ),
    );
  }

  Widget _metric(String label, String value) {
    return Column(
      children: [
        Text(value, style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
        Text(label, style: const TextStyle(fontSize: 10, color: Colors.grey, fontWeight: FontWeight.bold)),
      ],
    );
  }

  Widget _verticalDivider() => Container(height: 30, width: 1, color: Colors.grey[300]);

  // --- FIXED BUTTON FUNCTION ---
  Widget _offerButton(int amount, Color bg, Color text) {
    return SizedBox(
      height: 60,
      child: ElevatedButton(
        onPressed: () => _placeOffer(amount),
        style: ElevatedButton.styleFrom(
          backgroundColor: bg,
          foregroundColor: text,
          elevation: 0,
          side: BorderSide(color: Colors.grey.withOpacity(0.2)),
        ),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // Fix: Replaced 'opacity' param with 'color: text.withOpacity'
            Text("OFFER", style: TextStyle(fontSize: 8, color: text.withOpacity(0.8))),
            Text("+ ₹$amount", style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
          ],
        ),
      ),
    );
  }
}

// --- SCREEN 5: BATCH DETAILS ---
class BatchDetailsScreen extends StatelessWidget {
  final Batch batch;
  const BatchDetailsScreen({super.key, required this.batch});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Analysis: ${batch.id}")),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text("Physical Quality Report", style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
            const SizedBox(height: 10),
            _detailRow("Liter Weight", "${batch.literWeight} g/l"),
            _detailRow("Moisture", "${batch.moisture}%"),
            _detailRow("Size Grade", batch.grade),
            _detailRow("Thrips Damage", "Nil"),
            _detailRow("Color", "Deep Green"),
            
            const Divider(height: 40),
            
            const Text("Chemical Analysis", style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
            const SizedBox(height: 10),
            _detailRow("Pesticide Residue", "Below MRL (Passed)", isPositive: true),
            _detailRow("Aflatoxin", "Not Detected", isPositive: true),
            
            const SizedBox(height: 40),
            SizedBox(
              width: double.infinity,
              height: 50,
              child: OutlinedButton.icon(
                onPressed: () {},
                icon: const Icon(Icons.picture_as_pdf),
                label: const Text("Download Lab Certificate"),
              ),
            )
          ],
        ),
      ),
    );
  }

  Widget _detailRow(String label, String value, {bool isPositive = false}) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 12.0),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          Text(label, style: const TextStyle(color: Colors.grey, fontSize: 16)),
          Row(
            children: [
              Text(value, style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
              if (isPositive) const Padding(padding: EdgeInsets.only(left: 8), child: Icon(Icons.check_circle, color: Colors.green, size: 18)),
            ],
          )
        ],
      ),
    );
  }
}
