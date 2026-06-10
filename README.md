import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'package:carousel_slider/carousel_slider.dart';

void main() {
  runApp(const EthioGlobalNewsApp());
}

class EthioGlobalNewsApp extends StatelessWidget {
  const EthioGlobalNewsApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Ethio-Global News',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        brightness: Brightness.dark,
        primarySwatch: Colors.emerald,
        scaffoldBackgroundColor: const Color(0xFF020617), // ጥቁር ዘመናዊ ዳራ
      ),
      home: const NewsHomeScreen(),
    );
  }
}

// ==========================================
// ደረጃ 1፦ የዜና ዳታ ሞዴል (News Model)
// ==========================================
class NewsArticle {
  final String title;
  final String description;
  final String sourceName;
  final String imageUrl;
  final DateTime publishedAt;
  bool isEthiopiaPriority;

  NewsArticle({
    required this.title,
    required this.description,
    required this.sourceName,
    required this.imageUrl,
    required this.publishedAt,
    this.isEthiopiaPriority = false,
  });

  factory NewsArticle.fromJson(Map<String, dynamic> json) {
    String titleText = json['title'] ?? '';
    String descText = json['description'] ?? '';
    
    // ስለ ኢትዮጵያ መሆኑን ማረጋገጫ ሎጂክ
    bool priority = titleText.toLowerCase().contains('ethiopia') || 
                    descText.toLowerCase().contains('ethiopia') ||
                    titleText.toLowerCase().contains('addis ababa') ||
                    titleText.contains('ኢትዮጵያ');

    return NewsArticle(
      title: titleText,
      description: descText,
      sourceName: json['source']['name'] ?? 'ዓለም አቀፍ ዜና',
      imageUrl: json['urlToImage'] ?? 'https://images.unsplash.com/photo-1504711434969-e33886168f5c',
      publishedAt: DateTime.parse(json['publishedAt'] ?? DateTime.now().toIso8601String()),
      isEthiopiaPriority: priority,
    );
  }
}

// ==========================================
// ደረጃ 2፦ የትርጉም እና የማጣሪያ አገልግሎት (Services)
// ==========================================
class NewsService {
  // ማሳሰቢያ፡ እውነተኛ የኤፒአይ ቁልፎችን እዚህ ይተኩ
  final String apiKey = 'YOUR_NEWS_API_KEY'; 
  final String googleApiKey = 'YOUR_GOOGLE_TRANSLATE_API_KEY'; 

  Future<List<NewsArticle>> fetchGlobalNews() async {
    // [እኔ የጨመርኩት] የኤፒአይ ቁልፍ ከሌለ አፑ እንዳይዘጋ የሙከራ ዳታ (Mock Data) እንዲያሳይ ማድረግ
    if (apiKey == 'YOUR_NEWS_API_KEY') {
      await Future.delayed(const Duration(seconds: 2)); // የኢንተርኔት ፍጥነትን ለመምሰል
      return _getMockData();
    }

    try {
      final response = await http.get(Uri.parse('https://newsapi.org/v2/top-headlines?category=world&apiKey=$apiKey'));

      if (response.statusCode == 200) {
        Map<String, dynamic> data = jsonDecode(response.body);
        List<dynamic> articlesJson = data['articles'];
        
        List<NewsArticle> allNews = articlesJson.map((json) => NewsArticle.fromJson(json)).toList();

        // ስለ ኢትዮጵያ የሆኑትን ወደ ላይ ማውጣት (Sorting)
        allNews.sort((a, b) => (b.isEthiopiaPriority ? 1 : 0).compareTo(a.isEthiopiaPriority ? 1 : 0));
        
        // የመጀመሪያዎቹን 5 ዋና ዜናዎች ወደ አማርኛ መተርጎም
        for (int i = 0; i < allNews.length && i < 5; i++) {
          String translatedTitle = await translateToAmharic(allNews[i].title);
          // በአማርኛ ርዕስ መተካት
          allNews[i] = NewsArticle(
            title: translatedTitle,
            description: allNews[i].description,
            sourceName: allNews[i].sourceName,
            imageUrl: allNews[i].imageUrl,
            publishedAt: allNews[i].publishedAt,
            isEthiopiaPriority: allNews[i].isEthiopiaPriority,
          );
        }
        return allNews;
      } else {
        return _getMockData(); // ኤፒአይ ካልሰራ የሙከራ ዳታውን ያሳያል
      }
    } catch (e) {
      return _getMockData(); // ኢንተርኔት ከሌለ የሙከራ ዳታውን ያሳያል
    }
  }

  // ወደ አማርኛ አውቶማቲክ መተርጎሚያ ፈንክሽን
  Future<String> translateToAmharic(String text) async {
    if (text.isEmpty || googleApiKey == 'YOUR_GOOGLE_TRANSLATE_API_KEY') return text;
    
    try {
      final url = 'https://translation.googleapis.com/language/translate/v2?key=$googleApiKey';
      final response = await http.post(Uri.parse(url), body: {
        'q': text,
        'target': 'am', 
        'format': 'text',
      });

      if (response.statusCode == 200) {
        var data = jsonDecode(response.body);
        return data['data']['translations'][0]['translatedText'];
      }
    } catch (_) {}
    return text; 
  }

  // [እኔ የጨመርኩት] የሙከራ መረጃዎች (Mock Data) በአማርኛ
  List<NewsArticle> _getMockData() {
    return [
      NewsArticle(
        title: 'የኢትዮጵያ አየር መንገድ አዲስ የቴክኖሎጂ ማዕከል በአዲስ አበባ ሊገነባ መሆኑን አስታወቀ።',
        description: 'የአየር መንገዱ ዋና ስራ አስፈፃሚ አዲሱ ማዕከል በቴክኖሎጂ ዘርፍ ትልቅ እገዛ ያደርጋል ብለዋል።',
        sourceName: 'የሀገር ውስጥ ዜና',
        imageUrl: 'https://images.unsplash.com/photo-1540962351504-03099e0a754b',
        publishedAt: DateTime.now(),
        isEthiopiaPriority: true,
      ),
      NewsArticle(
        title: 'ስለ ታላቁ የኢትዮጵያ ህዳሴ ግድብ (ህዳሴ ግድብ) አዲስ ዓለም አቀፍ የጥናት ሪፖርት ወጣ።',
        description: 'የግድቡ የውሃ ሙሌት እና የኃይል ማመንጨት ሂደት በተሳካ ሁኔታ እየቀጠለ መሆኑ ተገልጿል።',
        sourceName: 'BBC News',
        imageUrl: 'https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05',
        publishedAt: DateTime.now().subtract(const Duration(hours: 2)),
        isEthiopiaPriority: true,
      ),
      NewsArticle(
        title: 'የአውሮፓ ህብረት አዲስ የኤኮኖሚ እና የንግድ ስምምነት መመሪያዎችን ይፋ አደረገ።',
        description: 'ይህ ስምምነት በታዳጊ ሀገራት ላይ የሚኖረው ተፅዕኖ ከፍተኛ እንደሆነ ተጠቅሷል።',
        sourceName: 'Reuters',
        imageUrl: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa',
        publishedAt: DateTime.now().subtract(const Duration(days: 1)),
        isEthiopiaPriority: false,
      ),
    ];
  }
}

// ==========================================
// ደረጃ 3፦ ዋናው የስክሪን ገጽታ (Home Screen)
// ==========================================
class NewsHomeScreen extends StatefulWidget {
  const NewsHomeScreen({Key? key}) : super(key: key);

  @override
  State<NewsHomeScreen> createState() => _NewsHomeScreenState();
}

class _NewsHomeScreenState extends State<NewsHomeScreen> {
  final NewsService _newsService = NewsService();
  late Future<List<NewsArticle>> _newsFuture;

  @override
  void initState() {
    super.initState();
    _newsFuture = _newsService.fetchGlobalNews(); // አፑ ሲከፈት መረጃ መሳብ ይጀምራል
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('ኢትዮ-ግሎባል ዜና', style: TextStyle(fontFamily: 'NotoSansEthiopic', fontWeight: FontWeight.bold)),
        backgroundColor: const Color(0xFF0F172A),
        elevation: 0,
        actions: [
          IconButton(
            icon: const Icon(Icons.refresh, color: Colors.emeraldAccent),
            onPressed: () {
              setState(() {
                _newsFuture = _newsService.fetchGlobalNews(); // ዜናዎችን እንደገና ማደስ
              });
            },
          )
        ],
      ),
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Padding(
              padding: EdgeInsets.all(16.0),
              child: Text(
                'ዋና ዋና ዜናዎች (በስላይድ)',
                style: TextStyle(color: Colors.emeraldAccent, fontSize: 18, fontWeight: FontWeight.bold, fontFamily: 'NotoSansEthiopic'),
              ),
            ),
            
            // [እኔ የጨመርኩት] FutureBuilder በመጠቀም ዳታው እስኪመጣ መጠበቅ
            FutureBuilder<List<NewsArticle>>(
              future: _newsFuture,
              builder: (context, snapshot) {
                if (snapshot.connectionState == ConnectionState.waiting) {
                  return const SizedBox(
                    height: 220,
                    child: Center(child: CircularProgressIndicator(color: Colors.emerald)),
                  );
                } else if (snapshot.hasError) {
                  return const SizedBox(
                    height: 220,
                    child: Center(child: Text('የሲስተም ስህተት አጋጥሟል! እባክዎ እንደገና ይሞክሩ።', style: TextStyle(fontFamily: 'NotoSansEthiopic'))),
                  );
                } else if (!snapshot.hasData || snapshot.data!.isEmpty) {
                  return const SizedBox(
                    height: 220,
                    child: Center(child: Text('ምንም ትኩስ ዜና አልተገኘም')),
                  );
                }

                // ዳታው በተሳካ ሁኔታ ሲመጣ ለዊጄቱ ያስረክባል
                return EthioNewsSliderWidget(articles: snapshot.data!);
              },
            ),
            
            // የአፑ የታችኛው ክፍል ይዘት ማስፋፊያ ቦታ
            const Padding(
              padding: EdgeInsets.all(16.0),
              child: Card(
                color: Color(0xFF0F172A),
                child: Padding(
                  padding: EdgeInsets.all(16.0),
                  child: Text(
                    '💡 ማሳሰቢያ፦ ይህ አፕሊኬሽን በመላው ዓለም ስለ ኢትዮጵያ የሚወሩ ዜናዎችን በራስ-ሰር አጣርቶ ቅድሚያ ይሰጣል። የእውነተኛ ዳታ ፍሰቱን ለማየት የራስዎን የኤፒአይ ቁልፎች (API Keys) በኮዱ ላይ ይተኩ።',
                    style: TextStyle(fontSize: 14, color: Colors.white70, fontFamily: 'NotoSansEthiopic'),
                  ),
                ),
              ),
            )
          ],
        ),
      ),
    );
  }
}

// ==========================================
// ደረጃ 4፦ በስላይድ የሚሄደው የዊጄት ገጽታ (UI)
// ==========================================
class EthioNewsSliderWidget extends StatelessWidget {
  final List<NewsArticle> articles;

  const EthioNewsSliderWidget({Key? key, required this.articles}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return CarouselSlider.builder(
      itemCount: articles.length > 5 ? 5 : articles.length, 
      options: CarouselOptions(
        height: 220.0,
        autoPlay: true, 
        autoPlayInterval: const Duration(seconds: 5), 
        enlargeCenterPage: true,
        viewportFraction: 0.9,
      ),
      itemBuilder: (context, index, realIndex) {
        final article = articles[index];
        return Container(
          margin: const EdgeInsets.all(5.0),
          // የካርዱ መስታወት መሰል ገጽታ (Glassmorphism Effect) ከፊል ግልጽነት ያለው
          decoration: BoxDecoration(
            borderRadius: BorderRadius.circular(15.0),
            image: DecorationImage(
              image: NetworkImage(article.imageUrl),
              fit: BoxFit.cover,
              colorFilter: ColorFilter.mode(Colors.black.withOpacity(0.4), BlendMode.darken),
            ),
          ),
          child: Stack(
            children: [
              if (article.isEthiopiaPriority)
                Positioned(
                  top: 10,
                  right: 10,
                  child: Container(
                    padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 5),
                    decoration: BoxDecoration(
                      color: Colors.emerald,
                      borderRadius: BorderRadius.circular(10),
                    ),
                    child: const Text(
                      'ቅድሚያ', 
                      style: TextStyle(color: Colors.white, fontSize: 12, fontWeight: FontWeight.bold, fontFamily: 'NotoSansEthiopic')
                    ),
                  ),
                ),
              Positioned(
                bottom: 15,
                left: 15,
                right: 15,
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      article.sourceName,
                      style: const TextStyle(color: Colors.emeraldAccent, fontSize: 12, fontWeight: FontWeight.w600),
                    ),
                    const SizedBox(height: 5),
                    Text(
                      article.title, 
                      maxLines: 2,
                      overflow: TextOverflow.ellipsis,
                      style: const TextStyle(
                        color: Colors.white,
                        fontSize: 16.0,
                        fontWeight: FontWeight.bold,
                        fontFamily: 'NotoSansEthiopic', 
                      ),
                    ),
                  ],
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}
