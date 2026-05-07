export default function HecterraWebsite() {
  const whatsappNumber = '918188889326';
  const calendlyLink = 'https://calendly.com/hecterra';
  const formSubmit = async (e) => {
    e.preventDefault();

    const uploadedFiles = e.target.documents.files;

    const uploadedUrls = [];

    for (const file of uploadedFiles) {
      const uploadFormData = new FormData();
      uploadFormData.append('file', file);
      uploadFormData.append('upload_preset', 'YOUR_CLOUDINARY_UPLOAD_PRESET');

      const uploadResponse = await fetch(
        'https://api.cloudinary.com/v1_1/YOUR_CLOUDINARY_CLOUD_NAME/auto/upload',
        {
          method: 'POST',
          body: uploadFormData,
        }
      );

      const uploadResult = await uploadResponse.json();
      uploadedUrls.push(uploadResult.secure_url);
    }

    const formData = {
      name: e.target.name.value,
      phone: e.target.phone.value,
      propertyType: e.target.propertyType.value,
      message: e.target.message.value,
      documents: uploadedUrls,
      createdAt: new Date().toISOString(),
    };

    try {
      await fetch('https://YOUR_SUPABASE_PROJECT.supabase.co/rest/v1/leads', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          apikey: 'YOUR_SUPABASE_API_KEY',
          Authorization: 'Bearer YOUR_SUPABASE_API_KEY',
          Prefer: 'return=minimal',
        },
        body: JSON.stringify(formData),
      });

      await fetch('https://api.web3forms.com/submit', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          access_key: 'YOUR_WEB3FORMS_ACCESS_KEY',
          subject: 'New Hecterra Consultation Request',
          from_name: 'Hecterra Verify',
          message: `New lead received:

Name: ${formData.name}
Phone: ${formData.phone}
Property Type: ${formData.propertyType}
Message: ${formData.message}
Documents: ${uploadedUrls.join(', ')}`,
        }),
      });

      alert('Consultation request submitted successfully.');
      e.target.reset();
    } catch (error) {
      console.error(error);
      alert('Something went wrong. Please try again.');
    }
  };
  const services = [
    {
      title: 'Legal Verification',
      desc: 'Independent property document verification, ownership checks, and title due diligence before purchase.',
    },
    {
      title: 'Possession Inspection',
      desc: 'Professional snag inspections to identify hidden construction defects before handover.',
    },
    {
      title: 'Builder Background Checks',
      desc: 'Research builder credibility, RERA status, delivery history, and litigation risks.',
    },
    {
      title: 'Land Risk Assessment',
      desc: 'Evaluate zoning, land use, legal exposure, and future investment potential.',
    },
  ];

  const steps = [
    'Upload Property Details',
    'Expert Verification Begins',
    'Inspection & Risk Analysis',
    'Receive Detailed Report',
  ];

  return (
    <div className="min-h-screen bg-[#0B0F14] text-white overflow-hidden">
      {/* Background Glow */}
      <div className="absolute top-0 left-0 w-[500px] h-[500px] bg-green-500/10 blur-3xl rounded-full" />
      <div className="absolute bottom-0 right-0 w-[400px] h-[400px] bg-emerald-500/10 blur-3xl rounded-full" />

      {/* Navbar */}
      <header className="relative z-10 border-b border-white/10 backdrop-blur-md">
        <div className="max-w-7xl mx-auto px-6 py-5 flex items-center justify-between">
          <div>
            <h1 className="text-2xl font-bold tracking-tight">
              Hecterra <span className="text-emerald-400">Verify</span>
            </h1>
            <p className="text-xs text-gray-400 tracking-[0.2em] uppercase mt-1">
              Property Intelligence & Inspection
            </p>
          </div>

          <nav className="hidden md:flex items-center gap-8 text-sm text-gray-300">
            <a href="#services" className="hover:text-white transition">Services</a>
            <a href="#process" className="hover:text-white transition">Process</a>
            <a href="#reports" className="hover:text-white transition">Reports</a>
            <a href="#contact" className="hover:text-white transition">Contact</a>
          </nav>

          <button className="bg-emerald-500 hover:bg-emerald-400 transition px-5 py-2 rounded-xl font-medium text-black">
            Book Inspection
          </button>
        </div>
      </header>

      {/* Hero Section */}
      <section className="relative z-10 max-w-7xl mx-auto px-6 pt-24 pb-20 grid lg:grid-cols-2 gap-16 items-center">
        <div>
          <div className="inline-flex items-center gap-2 border border-emerald-400/20 bg-emerald-400/10 px-4 py-2 rounded-full text-sm text-emerald-300 mb-6">
            Independent Buyer Protection Platform
          </div>

          <h2 className="text-5xl md:text-7xl font-bold leading-tight tracking-tight">
            Know What
            <br />
            You’re Buying
            <br />
            <span className="text-emerald-400">Before You Invest.</span>
          </h2>

          <p className="mt-8 text-lg text-gray-400 max-w-xl leading-relaxed">
            Hecterra Verify helps property buyers in India make safer real estate decisions through legal verification, due diligence, and professional possession inspections.
          </p>

          <div className="flex flex-wrap gap-4 mt-10">
            <button className="bg-emerald-500 hover:bg-emerald-400 transition px-7 py-4 rounded-2xl text-black font-semibold shadow-2xl shadow-emerald-500/20">
              Upload Property Documents
            </button>

            <button className="border border-white/10 hover:border-white/20 bg-white/5 backdrop-blur-md px-7 py-4 rounded-2xl font-medium text-white transition">
              View Sample Report
            </button>
          </div>

          <div className="grid grid-cols-3 gap-6 mt-16">
            <div>
              <h3 className="text-3xl font-bold">500+</h3>
              <p className="text-gray-400 text-sm mt-2">Properties Verified</p>
            </div>
            <div>
              <h3 className="text-3xl font-bold">100+</h3>
              <p className="text-gray-400 text-sm mt-2">Inspection Checkpoints</p>
            </div>
            <div>
              <h3 className="text-3xl font-bold">24h</h3>
              <p className="text-gray-400 text-sm mt-2">Initial Review Turnaround</p>
            </div>
          </div>
        </div>

        {/* Hero Card */}
        <div className="relative">
          <div className="absolute inset-0 bg-gradient-to-r from-emerald-500/20 to-transparent blur-3xl rounded-full" />

          <div className="relative bg-white/5 border border-white/10 backdrop-blur-2xl rounded-[32px] p-8 shadow-2xl">
            <div className="flex items-center justify-between mb-8">
              <div>
                <p className="text-gray-400 text-sm">Property Risk Score</p>
                <h3 className="text-3xl font-bold mt-2">Low Risk</h3>
              </div>

              <div className="w-20 h-20 rounded-full bg-emerald-500/20 border border-emerald-400/20 flex items-center justify-center text-emerald-300 text-xl font-bold">
                92%
              </div>
            </div>

            <div className="space-y-4">
              {[
                'Ownership Verified',
                'RERA Compliance Checked',
                'No Active Encumbrances Found',
                'Construction Defect Analysis Complete',
              ].map((item, index) => (
                <div
                  key={index}
                  className="flex items-center justify-between bg-black/20 border border-white/5 rounded-2xl px-5 py-4"
                >
                  <span className="text-gray-200">{item}</span>
                  <span className="text-emerald-400">✓</span>
                </div>
              ))}
            </div>

            <div className="mt-8 border border-amber-500/20 bg-amber-500/10 rounded-2xl p-5">
              <p className="text-sm text-amber-300 uppercase tracking-widest">
                Inspection Alert
              </p>
              <p className="text-gray-300 mt-2 leading-relaxed">
                Minor waterproofing concerns identified in master washroom corner joints.
              </p>
            </div>
          </div>
        </div>
      </section>

      {/* Services */}
      <section id="services" className="relative z-10 max-w-7xl mx-auto px-6 py-24">
        <div className="max-w-3xl mb-16">
          <p className="text-emerald-400 uppercase tracking-[0.3em] text-sm">
            Services
          </p>
          <h2 className="text-5xl font-bold mt-4 leading-tight">
            Modern Due Diligence for Smarter Property Decisions.
          </h2>
        </div>

        <div className="grid md:grid-cols-2 gap-8">
          {services.map((service, index) => (
            <div
              key={index}
              className="bg-white/5 border border-white/10 rounded-3xl p-8 hover:border-emerald-400/20 transition duration-300"
            >
              <div className="w-14 h-14 rounded-2xl bg-emerald-400/10 flex items-center justify-center mb-6 text-2xl">
                ◼
              </div>

              <h3 className="text-2xl font-semibold mb-4">{service.title}</h3>
              <p className="text-gray-400 leading-relaxed">{service.desc}</p>
            </div>
          ))}
        </div>
      </section>

      {/* Process */}
      <section id="process" className="relative z-10 bg-white/[0.03] border-y border-white/5">
        <div className="max-w-7xl mx-auto px-6 py-24">
          <div className="max-w-2xl mb-16">
            <p className="text-emerald-400 uppercase tracking-[0.3em] text-sm">
              Process
            </p>
            <h2 className="text-5xl font-bold mt-4">
              Transparent. Professional. Independent.
            </h2>
          </div>

          <div className="grid md:grid-cols-4 gap-8">
            {steps.map((step, index) => (
              <div
                key={index}
                className="relative bg-black/20 border border-white/10 rounded-3xl p-8"
              >
                <div className="text-6xl font-bold text-white/10 absolute top-4 right-6">
                  0{index + 1}
                </div>

                <div className="w-12 h-12 rounded-xl bg-emerald-500/10 flex items-center justify-center text-emerald-400 mb-6 font-bold">
                  {index + 1}
                </div>

                <h3 className="text-xl font-semibold leading-snug">{step}</h3>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Reports Section */}
      <section id="reports" className="relative z-10 max-w-7xl mx-auto px-6 py-24">
        <div className="grid lg:grid-cols-2 gap-16 items-center">
          <div>
            <p className="text-emerald-400 uppercase tracking-[0.3em] text-sm">
              Reports
            </p>
            <h2 className="text-5xl font-bold mt-4 leading-tight">
              Professional Reports Buyers Can Actually Understand.
            </h2>

            <p className="mt-8 text-lg text-gray-400 leading-relaxed">
              Every Hecterra report combines legal verification, visual inspection evidence, and structured risk analysis into one premium document.
            </p>

            <div className="mt-10 space-y-5">
              {[
                'Annotated defect photos',
                'Legal issue summaries',
                'Builder risk indicators',
                'Possession readiness score',
                'Expert recommendations',
              ].map((item, index) => (
                <div key={index} className="flex items-center gap-4">
                  <div className="w-6 h-6 rounded-full bg-emerald-500/20 flex items-center justify-center text-emerald-400 text-sm">
                    ✓
                  </div>
                  <p className="text-gray-300">{item}</p>
                </div>
              ))}
            </div>
          </div>

          <div className="bg-gradient-to-b from-white/10 to-white/[0.03] border border-white/10 rounded-[32px] p-8 backdrop-blur-2xl shadow-2xl">
            <div className="flex items-center justify-between border-b border-white/10 pb-5 mb-6">
              <div>
                <p className="text-gray-400 text-sm">Inspection Report</p>
                <h3 className="text-2xl font-bold mt-1">Luxury Apartment Audit</h3>
              </div>
              <div className="px-4 py-2 rounded-full bg-emerald-500/10 text-emerald-300 text-sm">
                Verified
              </div>
            </div>

            <div className="space-y-5">
              {[
                ['Legal Status', 'Clear'],
                ['RERA Compliance', 'Verified'],
                ['Waterproofing', 'Minor Issues'],
                ['Electrical Systems', 'Approved'],
                ['Builder History', 'Moderate Risk'],
              ].map((row, index) => (
                <div
                  key={index}
                  className="flex items-center justify-between bg-black/20 border border-white/5 rounded-2xl px-5 py-4"
                >
                  <span className="text-gray-400">{row[0]}</span>
                  <span className="font-medium">{row[1]}</span>
                </div>
              ))}
            </div>
          </div>
        </div>
      </section>

      {/* CTA */}
      <section id="contact" className="relative z-10 max-w-7xl mx-auto px-6 pb-24">
        <div className="bg-gradient-to-r from-emerald-500/20 to-white/[0.03] border border-white/10 rounded-[40px] p-10 md:p-16 backdrop-blur-2xl text-center">
          <p className="text-emerald-300 uppercase tracking-[0.3em] text-sm">
            Before You Buy, Verify.
          </p>

          <h2 className="text-4xl md:text-6xl font-bold mt-6 leading-tight max-w-4xl mx-auto">
            Make Safer Property Decisions With Hecterra Verify.
          </h2>

          <p className="text-gray-300 text-lg mt-8 max-w-2xl mx-auto leading-relaxed">
            Independent property verification, due diligence, and inspection services designed for modern buyers and investors.
          </p>

          <form
            onSubmit={formSubmit}
            className="max-w-3xl mx-auto mt-12 grid md:grid-cols-2 gap-5"
          >
            <input
              type="text"
              name="name"
              placeholder="Full Name"
              required
              className="bg-black/20 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-emerald-400"
            />

            <input
              type="tel"
              name="phone"
              placeholder="Phone Number"
              required
              className="bg-black/20 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-emerald-400"
            />

            <select
              name="propertyType"
              className="bg-black/20 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-emerald-400 text-gray-300"
            >
              <option>Apartment</option>
              <option>Plot / Land</option>
              <option>Commercial Property</option>
              <option>Villa / House</option>
            </select>

            <input
              type="file"
              name="documents"
              multiple
              className="bg-black/20 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-emerald-400 file:bg-emerald-500 file:border-0 file:px-4 file:py-2 file:rounded-lg file:text-black"
            />

            <input
              type="text"
              name="message"
              placeholder="Property Location / Message"
              className="bg-black/20 border border-white/10 rounded-2xl px-5 py-4 outline-none focus:border-emerald-400"
            />

            <button
              type="submit"
              className="bg-emerald-500 hover:bg-emerald-400 transition px-8 py-4 rounded-2xl text-black font-semibold shadow-2xl shadow-emerald-500/20"
            >
              Book Consultation
            </button>

            <a
              href={`https://wa.me/${whatsappNumber}`}
              target="_blank"
              rel="noopener noreferrer"
              className="border border-white/10 hover:border-white/20 bg-white/5 px-8 py-4 rounded-2xl transition flex items-center justify-center"
            >
              WhatsApp Us
            </a>
          </form>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t border-white/10 py-8 text-center text-gray-500 text-sm">
        © 2026 Hecterra Verify — Property Intelligence & Verification
      </footer>
    </div>
  );
}
