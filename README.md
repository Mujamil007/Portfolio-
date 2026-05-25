export default function PortfolioWebsite() {
  return (
    <div className="min-h-screen bg-gray-100 text-gray-900 font-sans">
      <header className="bg-blue-900 text-white py-10 px-6 text-center shadow-lg">
        <h1 className="text-5xl font-bold">Mujamil S</h1>
        <p className="mt-3 text-xl">Electrical and Electronics Engineering Student</p>
        <p className="mt-2">IoT | MATLAB | Embedded Systems | Web Development</p>
      </header>

      <section className="max-w-6xl mx-auto p-6 grid md:grid-cols-2 gap-6">
        <div className="bg-white rounded-2xl shadow-md p-6">
          <h2 className="text-2xl font-semibold mb-4 text-blue-800">About Me</h2>
          <p className="leading-7 text-gray-700">
            I am Mujamil S from Salem, currently pursuing Electrical and Electronics Engineering at
            K.S. Rangasamy College of Technology. I am passionate about IoT, embedded systems,
            MATLAB applications, and real-time monitoring systems. I enjoy solving engineering
            problems and leading technical initiatives.
          </p>
        </div>

        <div className="bg-white rounded-2xl shadow-md p-6">
          <h2 className="text-2xl font-semibold mb-4 text-blue-800">Education</h2>
          <ul className="space-y-3 text-gray-700">
            <li>
              <strong>B.E. Electrical and Electronics Engineering</strong><br />
              K.S. Rangasamy College of Technology
            </li>
            <li>
              <strong>HSC</strong><br />
              Bharathi Vidyalaya Hr Sec School, Salem
            </li>
          </ul>
        </div>

        <div className="bg-white rounded-2xl shadow-md p-6 md:col-span-2">
          <h2 className="text-2xl font-semibold mb-4 text-blue-800">Projects</h2>
          <div className="grid md:grid-cols-2 gap-4">
            <div className="border rounded-xl p-4 hover:shadow-lg transition">
              <h3 className="font-bold text-lg">Human Health Monitoring System</h3>
              <p className="text-gray-700 mt-2">
                Developed a real-time health monitoring system using MATLAB Mobile,
                ThingSpeak, and mobile sensors for tracking health parameters.
              </p>
            </div>

            <div className="border rounded-xl p-4 hover:shadow-lg transition">
              <h3 className="font-bold text-lg">IoT-Based Fertilizer Monitoring System</h3>
              <p className="text-gray-700 mt-2">
                Built an IoT-enabled monitoring system using Raspberry Pi, MQTT,
                Firebase, and industrial sensors for fertilizer management.
              </p>
            </div>

            <div className="border rounded-xl p-4 hover:shadow-lg transition">
              <h3 className="font-bold text-lg">ESP32-CAM Drone Project</h3>
              <p className="text-gray-700 mt-2">
                Working on an ESP32-based drone with live mobile display and image processing.
              </p>
            </div>

            <div className="border rounded-xl p-4 hover:shadow-lg transition">
              <h3 className="font-bold text-lg">EEE Department Web Portal</h3>
              <p className="text-gray-700 mt-2">
                Designing a department management portal using Node.js, MongoDB,
                and Firebase Storage for student activities and project uploads.
              </p>
            </div>
          </div>
        </div>

        <div className="bg-white rounded-2xl shadow-md p-6">
          <h2 className="text-2xl font-semibold mb-4 text-blue-800">Leadership & Activities</h2>
          <ul className="list-disc list-inside text-gray-700 space-y-2">
            <li>President – SPICEE Association (2025–2026)</li>
            <li>Coordinator – Dakshaa’25 & Dakshaa’26 Symposium</li>
            <li>TQI Student Volunteer</li>
            <li>Service Motto Volunteer</li>
          </ul>
        </div>

        <div className="bg-white rounded-2xl shadow-md p-6">
          <h2 className="text-2xl font-semibold mb-4 text-blue-800">Skills</h2>
          <div className="flex flex-wrap gap-3">
            {[
              'MATLAB',
              'IoT',
              'ESP32',
              'Arduino',
              'Node.js',
              'Firebase',
              'Embedded Systems',
              'Python',
              'Web Development'
            ].map((skill) => (
              <span
                key={skill}
                className="bg-blue-100 text-blue-800 px-4 py-2 rounded-full text-sm font-medium"
              >
                {skill}
              </span>
            ))}
          </div>
        </div>

        <div className="bg-white rounded-2xl shadow-md p-6 md:col-span-2">
          <h2 className="text-2xl font-semibold mb-4 text-blue-800">Paper Presentation</h2>
          <p className="text-gray-700 leading-7">
            Presented a paper titled <strong>“Human Health Monitoring Using MATLAB and Mobile Sensors”</strong>
            at Karpagam Institute of Technology. The presentation focused on real-time health
            monitoring using MATLAB Mobile sensors and cloud integration through ThingSpeak.
          </p>
        </div>

        <div className="bg-blue-900 text-white rounded-2xl shadow-md p-6 md:col-span-2 text-center">
          <h2 className="text-2xl font-semibold mb-3">Contact</h2>
          <p>Email: mujamil@example.com</p>
          <p>Location: Salem, Tamil Nadu</p>
          <p className="mt-4 text-sm text-blue-200">
            © 2026 Mujamil S — Portfolio Website
          </p>
        </div>
      </section>
    </div>
  );
}

