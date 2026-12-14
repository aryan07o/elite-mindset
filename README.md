import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';

void main() => runApp(const EliteMindsetApp());

class EliteMindsetApp extends StatelessWidget {
  const EliteMindsetApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Elite Mindset',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark(useMaterial3: true),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  final _title = TextEditingController();
  final _tags = TextEditingController();
  XFile? _video;
  bool _youtube = true;
  bool _instagram = true;
  DateTime? _when;

  Future<void> _pickVideo() async {
    final v = await ImagePicker().pickVideo(source: ImageSource.gallery);
    if (v != null) setState(() => _video = v);
  }

  Future<void> _pickWhen() async {
    final now = DateTime.now();
    final d = await showDatePicker(
      context: context,
      initialDate: now,
      firstDate: now,
      lastDate: now.add(const Duration(days: 365)),
    );
    if (d == null || !mounted) return;
    final t = await showTimePicker(
      context: context,
      initialTime: TimeOfDay.now(),
    );
    if (t == null) return;
    setState(() => _when = DateTime(d.year, d.month, d.day, t.hour, t.minute));
  }

  void _schedule() {
    final targets = [
      if (_youtube) 'YouTube Shorts',
      if (_instagram) 'Instagram Reels',
    ].join(', ');
    showDialog(
      context: context,
      builder: (_) => AlertDialog(
        title: const Text('Schedule preview'),
        content: Text(
          'Video: ${_video?.name ?? "not selected"}\n'
          'Title: ${_title.text}\n'
          'Hashtags: ${_tags.text}\n'
          'Platforms: ${targets.isEmpty ? "none" : targets}\n'
          'When: ${_when ?? "not set"}\n\n'
          'Publishing is not connected yet.',
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('OK'),
          ),
        ],
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Elite Mindset')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          ElevatedButton.icon(
            onPressed: _pickVideo,
            icon: const Icon(Icons.video_library),
            label: Text(_video == null ? 'Select video' : _video!.name),
          ),
          const SizedBox(height: 16),
          TextField(
            controller: _title,
            decoration: const InputDecoration(
              labelText: 'Title',
              border: OutlineInputBorder(),
            ),
          ),
          const SizedBox(height: 16),
          TextField(
            controller: _tags,
            decoration: const InputDecoration(
              labelText: 'Hashtags',
              border: OutlineInputBorder(),
            ),
          ),
          SwitchListTile(
            title: const Text('YouTube Shorts'),
            value: _youtube,
            onChanged: (v) => setState(() => _youtube = v),
          ),
          SwitchListTile(
            title: const Text('Instagram Reels'),
            value: _instagram,
            onChanged: (v) => setState(() => _instagram = v),
          ),
          ListTile(
            title: Text(_when == null ? 'Pick date and time' : _when.toString()),
            trailing: const Icon(Icons.schedule),
            onTap: _pickWhen,
          ),
          const SizedBox(height: 16),
          FilledButton(onPressed: _schedule, child: const Text('Schedule')),
        ],
      ),
    );
  }
}
